---
title: Architecture
---

# Architecture

Kim Appeltans
{: .byline }

Every student site runs on the same server, behind the same address, in the same database. WordPress Multisite reads the name in the browser's address bar and serves the matching student's site.

![Architecture: a visitor reaches a student site through sslip.io DNS, the Elastic IP, the security group and Apache on one EC2 server](assets/images/architecture.svg)

## How a request is served

1. A visitor opens `https://student01.100-23-240-250.sslip.io`.
2. The free sslip.io DNS service reads the IP address inside the name and answers `100.23.240.250`.
3. AWS delivers the request to the Elastic IP, and the security group lets it through because port 443 is open.
4. Apache terminates HTTPS with the Let's Encrypt certificate and hands the request to WordPress.
5. WordPress Multisite matches `student01` to site 2, reads that site's tables in MariaDB, and returns the page.

## AWS resources

| Resource | What it is | Setting used | Why |
|---|---|---|---|
| Region | The AWS location that holds the server | US West (Oregon), `us-west-2` | Pick one region and keep everything in it; resources in other regions are not shown. |
| AMI | The disk image the server boots from | Ubuntu Server 26.04 LTS, 64-bit x86, Canonical (verified provider) | Long-term support release with five years of security updates. The login user is `ubuntu`. |
| Instance type | The size of the virtual machine | `t3.micro`: 2 vCPU, 1 GiB memory | Enough for a demonstration and light class use. Move up a size as more students edit at once; see [Class sizes compared](choosing/class-sizes.md#sizing-a-shared-server). |
| Key pair | SSH key for terminal login | None | The instructor logs in through EC2 Instance Connect in the browser, which issues a short-lived key per session. |
| Elastic IP | A fixed public IPv4 address | `100.23.240.250` | Every site address contains this IP, so it must never change, even if the server is stopped and started. |
| Security group | The server's firewall | `student-web-sg`: inbound 443 (HTTPS), 80 (HTTP) and 22 (SSH) from anywhere | 443 and 80 serve the websites; 80 also answers Let's Encrypt's certificate check. 22 is for Instance Connect. |
| EBS volume | The server's disk | 8 GiB `gp3` | The system, WordPress and the database fill about half; student uploads share the rest. |

## Software on the server

| Component | Role | Where it lives |
|---|---|---|
| Apache 2 | Web server; HTTPS; redirects HTTP to HTTPS | `/etc/apache2/sites-available/wordpress*.conf` |
| PHP 8.5 | Runs WordPress | `/etc/php/8.5/apache2/conf.d/99-wordpress.ini` (upload and memory limits) |
| MariaDB | Database server; one database, `wordpress`, with a table set per site | `sudo mysql` |
| WordPress Multisite | The network of sites, in subdomain mode | `/var/www/wordpress` |
| WP-CLI | Command-line tool for managing WordPress | `/usr/local/bin/wp` |
| Certbot | Requests and renews the HTTPS certificate | `/etc/letsencrypt/live/class-sites/` |

## Design decisions

**One server instead of one per student.** A shared server costs about a twentieth as much and needs one set of updates. Students lose root access to a Linux machine, which this course does not need.

**Subdomains instead of folders.** `student01.<base>` looks like a website of its own and can later be swapped for a real domain in two minutes. Folders (`<base>/student01/`) would work but read as pages of one site.

**sslip.io instead of a purchased domain.** sslip.io resolves any name that contains an IP address to that address, at no cost and with no setup. The trade-off is that the addresses depend on the Elastic IP; if that address is released, every site address changes.

**Students are site administrators, not network administrators.** Each student fully controls their own site's content, theme and pages. Only the instructor can install plugins and themes, add sites or map domains, which keeps the shared server stable.

---

*Last updated December 17, 2026*
{: .updated }
