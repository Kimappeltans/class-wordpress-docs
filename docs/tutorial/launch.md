---
title: 1. Launch the server
---

# Lesson 1: Launch the server

Kim Appeltans
{: .byline }

Everything in this lesson happens on one page, **Launch an instance**. It takes about 15 minutes. Keep the [setup script](../reference/message-board-script.md) open in another tab.

## Step 1. Open EC2 in the right region

Sign in to the AWS console, type **EC2** in the search bar and open it. At the top right, the region must read **United States (Oregon)**; if not, click it and choose `us-west-2`. Click **Launch instance**.

![EC2 dashboard with the Launch instance button](../assets/images/ec2-dashboard.jpg){ loading=lazy }

!!! info "Why the region matters"
    A region is the physical AWS location your server lives in. Resources in one region are invisible from another, so if your server "disappears", check the region first.

## Step 2. Name the server

Under **Name and tags**, enter a name that identifies you, such as `web-jsmith`. The name becomes the instance's `Name` tag, which is how you and your instructor find your server in a shared account.

![The Launch an instance page](../assets/images/launch-wizard.jpg){ loading=lazy }

## Step 3. Choose the Ubuntu image

Under **Application and OS Images (Amazon Machine Image)**, click the **Ubuntu** tile. Check that the image is **Ubuntu Server 26.04 LTS (HVM), SSD Volume Type**, marked *Free tier eligible*, and that **Architecture** is **64-bit (x86)**.

![Ubuntu selected in Quick Start](../assets/images/name-and-ubuntu.jpg){ loading=lazy }

Note the **Username** field: `ubuntu`. That is the account you will log in as. LTS (long-term support) means five years of security updates.

## Step 4. Keep the instance type at t3.micro

Under **Instance type**, leave **t3.micro** (2 vCPU, 1 GiB memory, *Free tier eligible*). The box lists the hourly price; Linux is $0.0104 per hour.

![Image details and the t3.micro instance type](../assets/images/ami-and-instance-type.jpg){ loading=lazy }

## Step 5. Skip the key pair

Under **Key pair (login)**, choose **Proceed without a key pair (Not recommended)**. You will log in through the browser with **EC2 Instance Connect**, which creates a short-lived key for you each time. The "not recommended" label is about desktop SSH clients; it does not apply to browser access.

![Proceed without a key pair](../assets/images/proceed-without-key.jpg){ loading=lazy }

## Step 6. Set up the firewall

A **security group** is the server's firewall: its inbound rules list what may connect. Under **Network settings**, click **Edit**. Leave the VPC, **Subnet: No preference** and **Auto-assign public IP: Enable** as they are. Then:

1. Keep **Create security group**. Name it `web-<yourname>-sg`, with the description *Web server: SSH for admin, HTTP and HTTPS for visitors*.
2. Rule 1 is already there: type **ssh**, port 22, source **Anywhere**. Describe it as *SSH / EC2 Instance Connect*.
3. Click **Add security group rule**: type **HTTP** (port 80), source **Anywhere**, description *Public website (HTTP)*.
4. Click **Add security group rule** again: type **HTTPS** (port 443), source **Anywhere**, description *Public website (HTTPS)*.

![Security group with SSH, HTTP and HTTPS rules](../assets/images/security-group.jpg){ loading=lazy }

!!! warning "About the yellow 0.0.0.0/0 warning"
    It is expected: a public website has to accept visitors from any address. Port 22 is open to everyone only so browser login works. Once you are comfortable, set the SSH source to **My IP** and use a key pair, or use **Session Manager**, which needs no open port at all.

## Step 7. Leave storage at 8 GiB gp3

Under **Configure storage**, keep **1x 8 GiB gp3**: the server's virtual disk. The finished stack uses about half of it, leaving room for your code and data.

![Storage set to 8 GiB gp3](../assets/images/storage.jpg){ loading=lazy }

## Step 8. Paste the setup script into User data

Expand **Advanced details** and scroll to the end. In the **User data** box, paste the whole [setup script](../reference/message-board-script.md), starting with the line `#!/bin/bash`. Leave *User data has already been base64 encoded* unticked.

**User data** is a script EC2 runs once, as the administrator, on the server's first boot. It installs and configures everything, so every server built this way comes out identical.

## Step 9. Launch and find your instance

Check the **Summary** panel (1 instance, Ubuntu 26.04, t3.micro, new security group, 8 GiB) and click **Launch instance**. A green *Success* banner shows your instance ID.

![Launch success with the new instance ID](../assets/images/launch-success.jpg){ loading=lazy }

Click **Instances** in the left menu, select your instance and open the **Details** tab. Copy the **Public IPv4 address**.

![Instance details with the public IPv4 address](../assets/images/instance-details.jpg){ loading=lazy }

**Instance state** turns *Running* in under a minute. Wait 2 to 3 minutes more while the script installs the software; **Status check** moves from *Initializing* to *3/3 checks passed*.

## Check your progress

- [ ] Your instance is *Running* with *3/3 checks passed*
- [ ] The **Security** tab lists three inbound rules: 22, 80 and 443
- [ ] You have copied the public IPv4 address

[Next: lesson 2, connect and explore →](connect.md){ .md-button .md-button--primary }

---

*Last updated December 17, 2026*
{: .updated }
