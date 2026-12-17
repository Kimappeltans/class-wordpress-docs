---
title: Overview
---

# Classroom Cloud Platform

Kim Appeltans · Last updated December 16, 2026
{: .byline }

**Deploying and managing student websites on AWS.**

One Ubuntu server on Amazon EC2 hosts a separate WordPress website for every student in the class. Students sign in through their web browser and build their site with the standard WordPress editor. They never touch a terminal, a server or a database.

![A student's WordPress site served from the class server](assets/images/student-site.jpg){ loading=lazy }

## At a glance

| Item | Value |
|---|---|
| Cloud provider | Amazon Web Services (AWS), region US West (Oregon) `us-west-2` |
| Server | One EC2 virtual machine, `t3.micro` (2 vCPU, 1 GiB memory) |
| Operating system | Ubuntu Server 26.04 LTS |
| Web stack | Apache 2, PHP 8.5, MariaDB |
| Application | WordPress Multisite, one site per student |
| Student addresses | `https://studentNN.100-23-240-250.sslip.io` (free, no domain to buy) |
| HTTPS | Free Let's Encrypt certificate, renewed automatically |
| Running cost | About $12 a month for the whole class, server always on |

## Who this is for

<div class="grid cards" markdown>

-   **Instructors**

    ---

    Launch the server, install WordPress, create student accounts and manage the class.

    [→ Instructor guide](instructor/index.md)

-   **Students**

    ---

    Sign in, change your site's look, and add pages and posts.

    [→ Student guide](students/getting-started.md)

</div>

## Why one shared server

A server per student costs about twenty times as much and asks every student to manage Linux. A single WordPress Multisite server gives each student an isolated website and dashboard, while the instructor keeps one machine, one set of updates and one bill. [Choosing a server](choosing/index.md) compares server types, EC2 instance types and cloud providers, and explains each choice.

!!! info "Reference deployment"
    Every screenshot in this documentation comes from a working reference server, instance `i-063d1012272d684cb` in `us-west-2`, with network address `https://100-23-240-250.sslip.io`. Your server will have a different IP address and therefore different site addresses.
