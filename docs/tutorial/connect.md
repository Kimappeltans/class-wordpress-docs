---
title: 2. Connect and explore
---

# Lesson 2: Connect and explore

Kim Appeltans
{: .byline }

In this lesson you open a terminal on your server from the browser, confirm the setup finished, use the website and look at the data it stores.

## Step 10. Open a terminal in the browser

On the **Instances** page, select your instance and click **Connect**. On the **EC2 Instance Connect** tab, keep **Public subnet access** and the IPv4 address selected, leave the user name as `ubuntu`, and click **Connect**. A terminal opens in a new tab, logged in to your server.

![The Connect page with EC2 Instance Connect](../assets/images/connect-page.jpg){ loading=lazy }

## Step 11. Confirm the setup finished

Paste this line and press Enter:

```bash
tail -n 5 /var/log/webapp-setup.log; systemctl is-active apache2 mariadb; curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://localhost/
```

You should see:

1. `SETUP COMPLETE`: the script reached its last line
2. `active` twice: Apache and MariaDB are running
3. `HTTP 200`: the page answers

If the log has no `SETUP COMPLETE` yet, wait a minute and run the line again.

## Step 12. Open your website

In a new browser tab, go to `http://<your public IPv4 address>/`, typed with `http://`, not `https://`.

Post a message. It is saved in MariaDB and appears at the top of the list, and the counter goes up. Reload the page, or open it on your phone: the message is still there, because it comes from the database.

!!! note "If the browser refuses the page"
    Some browsers upgrade every address to `https://` (for example Chrome's *Always use secure connections*). Click **Continue to site** on the warning, or try another browser. Real HTTPS needs a domain name and a certificate; the [class server how-to](../instructor/index.md) sets that up for free.

## Step 13. Look inside the database

In the terminal:

```bash
sudo mysql -e 'SELECT id, name, LEFT(message,50) AS message, created_at FROM classapp.messages;'
```

Every message posted on the website is a row here. Two more commands worth knowing: `free -h` shows memory and swap, and `df -h /` shows disk use.

## Where things live on the server

| What | Where |
|---|---|
| The page (PHP) | `/var/www/html/index.php` |
| Database credentials, readable by the administrator and Apache only | `/etc/webapp/db.env` |
| Database and table | `classapp.messages` in MariaDB; `sudo mysql` opens an admin prompt |
| Setup log | `/var/log/webapp-setup.log` |
| Apache error log | `/var/log/apache2/error.log` |

## Try it: change the page

Open the page in the editor:

```bash
sudo nano /var/www/html/index.php
```

Change the heading `Class Message Board` to your own title, save with ++ctrl+o++, ++enter++, and exit with ++ctrl+x++. Reload the website: the change shows immediately, with no restart.

## If something goes wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| Browser times out on the IP address | HTTP rule missing, or the script is still running | **Security** tab: port 80 from `0.0.0.0/0` must be listed. Otherwise wait 3 minutes and retry. |
| Apache default page instead of the message board | The setup script did not run or stopped early | `sudo tail -n 40 /var/log/webapp-setup.log` shows the failing line. Check User data started with `#!/bin/bash`. |
| Page says *could not find driver* or shows a PHP error | A PHP package failed to install | `sudo apt-get install -y php-mysql php-mbstring && sudo systemctl restart apache2` |
| **Connect** fails: *Failed to connect to your instance* | Port 22 not open, or no public IP | The SSH rule must allow Anywhere (or the Instance Connect range for the region), and the instance needs a public IPv4 address. |
| Server slow, or MariaDB stops | Out of memory on 1 GiB | `free -h` should show 1.0Gi swap. If it shows 0B, rerun the swap lines from the script. |

The setup script runs only on the first boot. Editing User data on an existing instance does not rerun it; launch a new instance instead.

## Check your progress

- [ ] The setup check printed `SETUP COMPLETE`, `active`, `active` and `HTTP 200`
- [ ] Your message appears on the website and in the database query
- [ ] You changed the page heading and saw the change

[Next: lesson 3, stop and clean up →](clean-up.md){ .md-button .md-button--primary }

---

*Last updated December 17, 2026*
{: .updated }
