---
title: Setup script
---

# Setup script

Kim Appeltans
{: .byline }

`class-wordpress-setup.sh` turns a fresh Ubuntu 26.04 EC2 server with an Elastic IP into the class platform. See [Install WordPress](../instructor/install-wordpress.md) for how to run it.

[Download class-wordpress-setup.sh](../assets/class-wordpress-setup.sh){ .md-button }

| | |
|---|---|
| Usage | `sudo bash class-wordpress-setup.sh [number-of-students]` (default 20) |
| Runs for | 5 to 8 minutes on `t3.micro` |
| Writes logins to | `/root/class-logins.csv` (root only) |
| Writes its log to | `/var/log/class-wordpress-setup.log` |
| Needs | Outbound internet (Ubuntu packages, wordpress.org, GitHub for WP-CLI, Let's Encrypt) and inbound port 80 |

```bash title="class-wordpress-setup.sh" linenums="1"
#!/bin/bash
# class-wordpress-setup.sh
# Installs Apache, PHP, MariaDB and WordPress Multisite (subdomains) on Ubuntu 26.04,
# creates one site and one login per student, and adds a free Let's Encrypt certificate.
#
# Usage:   sudo bash class-wordpress-setup.sh [number-of-students]   (default 20)
# Logins:  written to /root/class-logins.csv (readable by root only)
# Log:     /var/log/class-wordpress-setup.log
set -euo pipefail
STUDENTS="${1:-20}"
exec > >(tee /var/log/class-wordpress-setup.log) 2>&1
export DEBIAN_FRONTEND=noninteractive
WP=/var/www/wordpress

# 0) Work out the base address from this server's public IP (the Elastic IP)
TOKEN=$(curl -fsS -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
IP=$(curl -fsS -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/public-ipv4)
BASE="${IP//./-}.sslip.io"
echo "Base address: $BASE"

# 1) Swap, so 1 GiB of memory is enough
if [ ! -f /swapfile ]; then
  fallocate -l 1G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
  echo '/swapfile none swap sw 0 0' >> /etc/fstab
fi

# 2) Packages
apt-get update
apt-get install -y apache2 mariadb-server php libapache2-mod-php php-mysql php-mbstring \
  php-curl php-gd php-xml php-zip php-intl unzip certbot
apt-get install -y php-imagick || true
a2enmod rewrite ssl headers
PHPV=$(php -r 'echo PHP_MAJOR_VERSION.".".PHP_MINOR_VERSION;')
printf 'upload_max_filesize = 64M\npost_max_size = 64M\nmemory_limit = 256M\nmax_execution_time = 120\n' \
  > /etc/php/$PHPV/apache2/conf.d/99-wordpress.ini
systemctl enable --now apache2 mariadb

# 3) Database
DB_PASS=$(openssl rand -hex 16)
mysql <<SQL
CREATE DATABASE IF NOT EXISTS wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'wpuser'@'localhost' IDENTIFIED BY '${DB_PASS}';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
SQL

# 4) WP-CLI
curl -fsSL -o /usr/local/bin/wp https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
chmod +x /usr/local/bin/wp
mkdir -p $WP && chown www-data:www-data $WP
W="sudo -u www-data WP_CLI_CACHE_DIR=/tmp/wp-cli-cache wp --path=$WP"

# 5) Apache site for the base name and every *.base name
cat > /etc/apache2/sites-available/wordpress.conf <<CONF
<VirtualHost *:80>
  ServerName $BASE
  ServerAlias *.$BASE
  DocumentRoot $WP
  <Directory $WP>
    AllowOverride All
    Require all granted
  </Directory>
</VirtualHost>
CONF
a2dissite 000-default
a2ensite wordpress
systemctl reload apache2

# 6) WordPress Multisite
ADMIN_PW=$(openssl rand -base64 18 | tr -dc 'A-Za-z0-9' | head -c 16)
$W core download
$W config create --dbname=wordpress --dbuser=wpuser --dbpass="$DB_PASS" --dbhost=localhost
$W core multisite-install --subdomains --url="https://$BASE" --title="Class Websites" \
  --admin_user=instructor --admin_password="$ADMIN_PW" --admin_email=instructor@example.com --skip-email
cat > $WP/.htaccess <<'HT'
RewriteEngine On
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteRule ^wp-admin$ wp-admin/ [R=301,L]
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^(wp-(content|admin|includes).*) $1 [L]
RewriteRule ^(.*\.php)$ $1 [L]
RewriteRule . index.php [L]
HT
chown www-data:www-data $WP/.htaccess

# 7) One site and one login per student
LOGINS=/root/class-logins.csv
echo "role,username,password,site,login" > $LOGINS
echo "network admin,instructor,$ADMIN_PW,https://$BASE,https://$BASE/wp-admin/network/" >> $LOGINS
for i in $(seq -w 1 "$STUDENTS"); do
  U="student$i"
  P=$(openssl rand -base64 18 | tr -dc 'A-Za-z0-9' | head -c 16)
  $W user create "$U" "$U@example.com" --user_pass="$P" --role=subscriber
  $W site create --slug="$U" --title="$U website" --email="$U@example.com"
  echo "student,$U,$P,https://$U.$BASE,https://$U.$BASE/wp-admin/" >> $LOGINS
done
chmod 600 $LOGINS
$W search-replace "http://student" "https://student" --network --skip-columns=guid

# 8) HTTPS certificate for the base name and every student name
DOMS="-d $BASE"
for i in $(seq -w 1 "$STUDENTS"); do DOMS="$DOMS -d student$i.$BASE"; done
certbot certonly --webroot -w $WP $DOMS --cert-name class-sites \
  --non-interactive --agree-tos --register-unsafely-without-email
cat > /etc/apache2/sites-available/wordpress-ssl.conf <<CONF
<VirtualHost *:443>
  ServerName $BASE
  ServerAlias *.$BASE
  DocumentRoot $WP
  <Directory $WP>
    AllowOverride All
    Require all granted
  </Directory>
  SSLEngine on
  SSLCertificateFile /etc/letsencrypt/live/class-sites/fullchain.pem
  SSLCertificateKeyFile /etc/letsencrypt/live/class-sites/privkey.pem
</VirtualHost>
CONF
cat > /etc/apache2/sites-available/wordpress.conf <<CONF
<VirtualHost *:80>
  ServerName $BASE
  ServerAlias *.$BASE
  DocumentRoot $WP
  RewriteEngine On
  RewriteCond %{REQUEST_URI} !^/\.well-known/
  RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
</VirtualHost>
CONF
a2ensite wordpress-ssl
systemctl reload apache2

echo
echo "SETUP COMPLETE"
echo "Network admin: https://$BASE/wp-admin/network/"
echo "Logins:        sudo cat $LOGINS"
```

---

*Last updated December 17, 2026*
{: .updated }
