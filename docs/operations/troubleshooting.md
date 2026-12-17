---
title: Troubleshooting
---

# Troubleshooting

Kim Appeltans
{: .byline }

| Symptom | Likely cause | Fix |
|---|---|---|
| No site loads; the browser times out | The server is stopped, or the security group is missing port 443 or 80 | **Instances**: state must be *Running*. **Security** tab: inbound 443 and 80 from `0.0.0.0/0`. |
| Every site address stopped working after a restart | The server has no Elastic IP, so its public IP changed | Associate the Elastic IP again; see [Fixed address](../instructor/fixed-address.md). |
| Browser warns the connection is not private | The certificate does not cover that address (a new student or custom domain) | Add the name to the certificate; see [Manage students](../instructor/manage-students.md#add-a-student). |
| Setup script stopped at the certbot step | Let's Encrypt could not reach the server on port 80, or a name did not resolve | Check port 80 is open and that `nslookup student01.<base>` returns your Elastic IP, then rerun the certbot command from step 8 of the script. |
| "Error establishing a database connection" | MariaDB is stopped or out of memory | `sudo systemctl restart mariadb`. If it repeats, check `free -h` and move to `t3.small`. |
| Dashboard is slow when the whole class works | The server is too small for the number of students editing at once | Change the instance type to `t3.small`; see [Costs](costs.md#change-the-server-size). |
| Student cannot sign in | Wrong password, or signing in at another student's address | Reset the password in **Network Admin → Users**; check the address. |
| Upload fails: "exceeds the maximum upload size" | File larger than 64 MB | Compress the file, or raise `upload_max_filesize` and `post_max_size` in `/etc/php/8.5/apache2/conf.d/99-wordpress.ini`, then `sudo systemctl reload apache2`. |
| Instance Connect fails to connect | Port 22 closed, or no public IP | Security group must allow 22 from the Instance Connect range or anywhere; the server needs its Elastic IP. |

## Useful commands

```bash
# WordPress command-line shortcut
W="sudo -u www-data wp --path=/var/www/wordpress"

$W site list --fields=blog_id,url          # all sites
$W user list --network --fields=user_login # all users
$W core update && $W plugin update --all   # update WordPress and plugins
systemctl is-active apache2 mariadb        # services running?
sudo certbot certificates                  # certificate names and expiry
free -h && df -h /                         # memory and disk
sudo tail -n 50 /var/log/apache2/error.log # web server errors
```

## Logs

| Log | Path |
|---|---|
| Setup script | `/var/log/class-wordpress-setup.log` |
| Apache errors | `/var/log/apache2/error.log` |
| Apache access | `/var/log/apache2/access.log` |
| Certificate renewals | `/var/log/letsencrypt/letsencrypt.log` |

---

*Last updated December 17, 2026*
{: .updated }
