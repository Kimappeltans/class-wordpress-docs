---
title: Tutorial overview
---

# Tutorial: your first web server on EC2

Kim Appeltans
{: .byline }

**Audience:** anyone new to cloud servers: students, teaching assistants and instructors. No Linux experience needed.
**Time:** about 45 minutes. **Cost:** a few cents if you delete the server when you finish.

In this tutorial you launch one Ubuntu server on Amazon EC2 and put a live, database-driven website on it: a **Class Message Board** where visitors post messages that are saved in a database and shown back on the page. A setup script installs everything on the first boot, so you never type on the server until you choose to.


## What you will learn

- How the pieces of a cloud server fit together: region, machine image, instance type, firewall, disk and public address
- How a **LAMP** stack serves a dynamic page:
    - **Linux:** Ubuntu Server 26.04 LTS, the operating system
    - **Apache:** the web server; it listens on port 80 and hands `.php` pages to PHP
    - **MariaDB:** the database; it stores the messages
    - **PHP:** runs on every request, reads and writes the database, and builds the HTML page
- How to connect to a server from the browser, check that it works and look inside its database
- How to stop, restart and delete a server so it does not keep billing

The page is *dynamic*: it is built fresh on each request from what is in the database, and the form writes new rows to it. Nothing about the content is fixed in an HTML file.

## Before you begin

- [ ] An AWS account where you can launch EC2 instances (your own, an AWS Academy Learner Lab sandbox, or an IAM user your instructor created)
- [ ] The setup script, open in another tab: [Message board setup script](../reference/message-board-script.md)
- [ ] The region your instructor named. This tutorial uses **US West (Oregon), `us-west-2`**

!!! tip "Teaching this to a class?"
    Each student builds their own server in this tutorial. That is ideal for learning, but costs grow with class size. See [Class sizes compared](../choosing/class-sizes.md) for when to switch to one shared server.

## Lessons

| Lesson | You will | Time |
|---|---|---|
| [1. Launch the server](launch.md) | Fill in the **Launch an instance** form and start the setup script | 15 min |
| [2. Connect and explore](connect.md) | Open a terminal in the browser, check the setup, use the website and query the database | 20 min |
| [3. Stop and clean up](clean-up.md) | Stop, restart and delete the server, and review what you built | 10 min |

[Start lesson 1 →](launch.md){ .md-button .md-button--primary }

---

*Last updated December 17, 2026*
{: .updated }
