---
title: 3. Install WordPress
---

# Install WordPress Multisite

Kim Appeltans
{: .byline }

One script installs the web stack, WordPress Multisite, a site and login for each student, and the HTTPS certificate. It runs for about 5 to 8 minutes.

## 3.1 Open a terminal on the server

1. On the **Instances** page, select your server and click **Connect**.
2. On the **EC2 Instance Connect** tab, keep **Public subnet access**, the IPv4 address (your Elastic IP) and the user name `ubuntu`.
3. Click **Connect**. A terminal opens in a new browser tab.

![Connect to instance with EC2 Instance Connect](../assets/images/connect-page.jpg){ loading=lazy }

## 3.2 Create the setup script

In the terminal, open an empty file:

```bash
nano class-wordpress-setup.sh
```

Copy the whole script from [Reference → Setup script](../reference/install-script.md) (use the copy button at the top right of the code block), paste it into the terminal window, then press ++ctrl+o++, ++enter++ to save and ++ctrl+x++ to exit.

## 3.3 Run it

Pass the number of students; the default is 20.

```bash
sudo bash class-wordpress-setup.sh 20
```

What each part of that command does:

| Part | Meaning |
|---|---|
| `sudo` | Run as the administrator (root), needed to install software |
| `bash` | Run the file with the Bash shell |
| `class-wordpress-setup.sh` | The script you just saved |
| `20` | The number of student sites to create; change it for your class |

The script prints each step as it runs. It ends with:

```text
SETUP COMPLETE
Network admin: https://100-23-240-250.sslip.io/wp-admin/network/
Logins:        sudo cat /root/class-logins.csv
```

## 3.4 Check the result

List the sites and confirm Apache and MariaDB are running:

```bash
sudo -u www-data wp --path=/var/www/wordpress site list --fields=blog_id,url
systemctl is-active apache2 mariadb
```

![Terminal showing the site list and both services active](../assets/images/terminal-site-list.jpg){ loading=lazy }

Then open your base address in a browser. The network's main site appears, served over HTTPS.

![The class network's main site](../assets/images/network-home.jpg){ loading=lazy }

## What the script does

| Step | Action |
|---|---|
| 0 | Reads the server's public IP from the EC2 metadata service and builds the base address |
| 1 | Adds 1 GiB of swap so 1 GiB of memory is enough |
| 2 | Installs Apache, PHP 8.5 with WordPress's extensions, MariaDB and Certbot; raises the upload limit to 64 MB |
| 3 | Creates the `wordpress` database and a database user with a random password |
| 4 | Installs WP-CLI |
| 5 | Configures Apache to answer for the base address and every `*.base` subdomain |
| 6 | Downloads WordPress and installs it as a Multisite network in subdomain mode |
| 7 | Creates `student01` … `studentNN`: one user and one site each, with random passwords saved to `/root/class-logins.csv` |
| 8 | Requests one Let's Encrypt certificate covering every site address and redirects HTTP to HTTPS |

!!! warning "Run it once, on a fresh server"
    The script expects a new Ubuntu server. Running it a second time stops with an error at the database or WordPress step rather than overwriting the class. To add students later, follow [Manage students](manage-students.md#add-a-student).

[Next: manage students →](manage-students.md){ .md-button .md-button--primary }

---

*Last updated December 17, 2026*
{: .updated }
