---
title: 4. Manage students
---

# Manage students

Kim Appeltans
{: .byline }

All student administration happens in two places: the **WordPress Network Admin** in the browser for everyday tasks, and **WP-CLI** in the terminal for bulk tasks.

## Hand out logins

The setup script saved every login to a file on the server. Show it in the Instance Connect terminal:

```bash
sudo cat /root/class-logins.csv
```

Each row has the username, password, site address and login page. Give each student only their own row, for example on a printed slip or in a private message. Ask students to change their password at first sign-in (**Users → Profile → New password**).

!!! danger "Keep the logins file private"
    The file holds every password, including the network administrator's. Do not post it in a shared folder, a class chat or this documentation.

## Sign in as network administrator

Open `https://<base>/wp-admin/network/` and sign in as `instructor`. **My Sites → Network Admin** lists every site and user.

| Task | Where in Network Admin |
|---|---|
| See all student sites | **Sites → All Sites** |
| Reset a student's password | **Users → All Users → Edit** → **Set New Password** |
| Install a theme or plugin for students to use | **Themes** or **Plugins → Add New**, then **Network Enable** (themes) |
| Archive or delete a site at the end of term | **Sites → All Sites** → hover the site → **Archive** or **Delete** |

## Add a student

In the terminal, set up the `wp` shortcut once per session, then create the user and the site. Replace `student21` with the new name.

```bash
W="sudo -u www-data wp --path=/var/www/wordpress"
BASE=$(sudo -u www-data wp --path=/var/www/wordpress option get siteurl | sed 's#https://##')
P=$(openssl rand -base64 18 | tr -dc 'A-Za-z0-9' | head -c 16)

$W user create student21 student21@example.com --user_pass="$P" --role=subscriber
$W site create --slug=student21 --title="student21 website" --email=student21@example.com
$W search-replace "http://student21" "https://student21" --network --skip-columns=guid
echo "student21  $P  https://student21.$BASE/wp-admin/"
```

Then add the new address to the HTTPS certificate. Set `N` to the new total number of students:

```bash
N=21
DOMS="-d $BASE"; for i in $(seq -w 1 $N); do DOMS="$DOMS -d student$i.$BASE"; done
sudo certbot certonly --webroot -w /var/www/wordpress --cert-name class-sites --expand $DOMS --non-interactive
sudo systemctl reload apache2
```

## Use a student's own domain

A student who owns a domain, for example `janesmith.com`, can use it instead of the sslip.io address.

1. **Student:** at their domain registrar, add an **A record** for `janesmith.com` (and `www`) pointing to the class Elastic IP, for example `100.23.240.250`.
2. **Instructor:** in **Network Admin → Sites → Edit** for that student, change **Site Address (URL)** to `https://janesmith.com` and save.
3. **Instructor:** give the domain its own HTTPS certificate and Apache site. In the terminal, set `D` to the domain:

    ```bash
    D=janesmith.com
    sudo certbot certonly --webroot -w /var/www/wordpress --cert-name $D -d $D -d www.$D \
      --non-interactive --agree-tos --register-unsafely-without-email
    sudo tee /etc/apache2/sites-available/$D-ssl.conf > /dev/null <<CONF
    <VirtualHost *:443>
      ServerName $D
      ServerAlias www.$D
      DocumentRoot /var/www/wordpress
      <Directory /var/www/wordpress>
        AllowOverride All
        Require all granted
      </Directory>
      SSLEngine on
      SSLCertificateFile /etc/letsencrypt/live/$D/fullchain.pem
      SSLCertificateKeyFile /etc/letsencrypt/live/$D/privkey.pem
    </VirtualHost>
    CONF
    sudo a2ensite $D-ssl && sudo systemctl reload apache2
    ```

Wait until the A record has spread (usually minutes, at most a day) before step 3, or the certificate request fails.

## What students can and cannot do

| Students can | Only the instructor can |
|---|---|
| Write pages and posts, upload images and media | Install or delete plugins and themes |
| Choose and customize any theme the instructor enabled | Create, archive or delete sites |
| Edit menus, site title, logo and colors | Map custom domains |
| Add users to their own site | Change server or network settings |

---

*Last updated December 17, 2026*
{: .updated }
