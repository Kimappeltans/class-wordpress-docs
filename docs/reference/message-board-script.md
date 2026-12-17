---
title: Message board script
---

# Message board setup script

Kim Appeltans
{: .byline }

`message-board-setup.sh` is the User data script for the [tutorial](../tutorial/index.md). It runs once, as the administrator, on the server's first boot, and writes its progress to `/var/log/webapp-setup.log`.

[Download message-board-setup.sh](../assets/message-board-setup.sh){ .md-button }

## What it does

1. Adds 1 GiB of swap, so MariaDB and PHP fit on a 1 GiB `t3.micro`
2. Installs Apache, MariaDB and PHP
3. Creates the `classapp` database with a least-privilege user and a random password
4. Stores that password outside the web folder, in `/etc/webapp/db.env`, readable only by the administrator and Apache
5. Writes the message board page, which uses prepared statements (against SQL injection) and escapes all output (against script injection)

## The script

Copy everything below into the **User data** field in [lesson 1, step 8](../tutorial/launch.md#step-8-paste-the-setup-script-into-user-data).

```bash title="message-board-setup.sh" linenums="1"
#!/bin/bash
# EC2 user data: Ubuntu + Apache + PHP + MariaDB "Class Message Board"
# Runs once, as root, on first boot. Log: /var/log/webapp-setup.log
set -euxo pipefail
exec > /var/log/webapp-setup.log 2>&1
export DEBIAN_FRONTEND=noninteractive

# 1) Add 1 GiB swap so the 1 GiB t3.micro doesn't run out of memory
if [ ! -f /swapfile ]; then
  fallocate -l 1G /swapfile
  chmod 600 /swapfile
  mkswap /swapfile
  swapon /swapfile
  echo '/swapfile none swap sw 0 0' >> /etc/fstab
fi

# 2) Install the web stack
apt-get update
apt-get install -y apache2 mariadb-server php libapache2-mod-php php-mysql php-mbstring
systemctl enable --now apache2 mariadb

# 3) Create the database, a least-privilege app user, and a table
DB_PASS=$(openssl rand -hex 16)
mysql <<SQL
CREATE DATABASE IF NOT EXISTS classapp CHARACTER SET utf8mb4;
CREATE USER IF NOT EXISTS 'appuser'@'localhost' IDENTIFIED BY '${DB_PASS}';
GRANT SELECT, INSERT, UPDATE, DELETE ON classapp.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
USE classapp;
CREATE TABLE IF NOT EXISTS messages (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(80) NOT NULL,
  message VARCHAR(500) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO messages (name, message) VALUES ('Server', 'Hello from Ubuntu on EC2!');
SQL

# 4) Keep DB credentials out of the web root
mkdir -p /etc/webapp
printf 'DB_HOST=localhost\nDB_NAME=classapp\nDB_USER=appuser\nDB_PASS=%s\n' "$DB_PASS" > /etc/webapp/db.env
chown root:www-data /etc/webapp/db.env
chmod 640 /etc/webapp/db.env

# 5) The dynamic page
rm -f /var/www/html/index.html
cat > /var/www/html/index.php <<'PHP'
<?php
$env = parse_ini_file('/etc/webapp/db.env');
$pdo = new PDO(
  "mysql:host={$env['DB_HOST']};dbname={$env['DB_NAME']};charset=utf8mb4",
  $env['DB_USER'], $env['DB_PASS'],
  [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]
);
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
  $name = trim($_POST['name'] ?? '');
  $msg  = trim($_POST['message'] ?? '');
  if ($name !== '' && $msg !== '') {
    $st = $pdo->prepare('INSERT INTO messages (name, message) VALUES (?, ?)');
    $st->execute([mb_substr($name, 0, 80), mb_substr($msg, 0, 500)]);
  }
  header('Location: /');
  exit;
}
$rows  = $pdo->query('SELECT name, message, created_at FROM messages ORDER BY id DESC LIMIT 50')->fetchAll(PDO::FETCH_ASSOC);
$count = $pdo->query('SELECT COUNT(*) FROM messages')->fetchColumn();
function h($s) { return htmlspecialchars($s, ENT_QUOTES, 'UTF-8'); }
?>
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Class Message Board</title>
<style>
 body{font-family:system-ui,sans-serif;max-width:720px;margin:40px auto;padding:0 16px;color:#1d2433;background:#f6f7f9}
 h1{margin-bottom:4px} .meta{color:#5b6475;font-size:14px;margin-bottom:24px}
 form{background:#fff;padding:16px;border-radius:10px;box-shadow:0 1px 3px rgba(0,0,0,.08);margin-bottom:24px}
 input,textarea{width:100%;box-sizing:border-box;padding:10px;margin:6px 0 12px;border:1px solid #ccd2dd;border-radius:6px;font:inherit}
 button{background:#1f6feb;color:#fff;border:0;padding:10px 18px;border-radius:6px;font:inherit;cursor:pointer}
 .msg{background:#fff;padding:12px 16px;border-radius:10px;margin-bottom:10px;box-shadow:0 1px 3px rgba(0,0,0,.06)}
 .msg b{display:block} .msg small{color:#5b6475}
</style>
</head>
<body>
<h1>Class Message Board</h1>
<div class="meta">Served by <?= h(gethostname()) ?> &middot; PHP <?= h(PHP_VERSION) ?> &middot; <?= (int)$count ?> messages stored in MariaDB</div>
<form method="post">
  <label>Your name<input name="name" maxlength="80" required></label>
  <label>Message<textarea name="message" maxlength="500" rows="3" required></textarea></label>
  <button type="submit">Post message</button>
</form>
<?php foreach ($rows as $r): ?>
  <div class="msg"><b><?= h($r['name']) ?></b><?= nl2br(h($r['message'])) ?><br><small><?= h($r['created_at']) ?> UTC</small></div>
<?php endforeach; ?>
</body>
</html>
PHP
chown www-data:www-data /var/www/html/index.php
systemctl restart apache2
echo "SETUP COMPLETE"
```

---

*Last updated December 17, 2026*
{: .updated }
