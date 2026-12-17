---
title: 1. Launch the server
---

# Launch the server

Kim Appeltans
{: .byline }

Create one Ubuntu virtual machine on Amazon EC2 with a firewall that lets web visitors in. Everything happens on a single page, **Launch an instance**.

## 1.1 Open EC2

1. In the AWS console, type **EC2** in the search bar and open it.
2. Check the region at the top right reads **United States (Oregon)**.
3. Click **Launch instance**.

![EC2 dashboard in us-west-2 with the Launch instance button](../assets/images/ec2-dashboard.jpg){ loading=lazy }

## 1.2 Name the server

Under **Name and tags**, enter a name such as `class-wordpress`. The name becomes the instance's `Name` tag, which is how you find it later. (The screenshots show the reference server, named `student-web-01`.)

![The Launch an instance page](../assets/images/launch-wizard.jpg){ loading=lazy }

## 1.3 Choose Ubuntu

Under **Application and OS Images (Amazon Machine Image)**, click the **Ubuntu** tile. Confirm the image is **Ubuntu Server 26.04 LTS (HVM), SSD Volume Type**, marked *Free tier eligible*.

![Ubuntu selected in Quick Start](../assets/images/name-and-ubuntu.jpg){ loading=lazy }

## 1.4 Keep the instance type

Leave **Architecture** at **64-bit (x86)** and **Instance type** at **t3.micro** (2 vCPU, 1 GiB memory). The **Username** shown for this image, `ubuntu`, is the account you will log in as.

![AMI details and the t3.micro instance type](../assets/images/ami-and-instance-type.jpg){ loading=lazy }

!!! note "When to choose t3.small"
    `t3.micro` is enough for a demonstration. For a live class where all students edit at once, choose `t3.small` (2 GiB memory). You can also change it later; see [Costs](../operations/costs.md#change-the-server-size).

## 1.5 Skip the key pair

Under **Key pair (login)**, open the dropdown and choose **Proceed without a key pair (Not recommended)**. You will log in with **EC2 Instance Connect** in the browser, which creates a temporary key for each session, so there is no private key file to store or lose.

![Key pair section](../assets/images/key-pair-section.jpg){ loading=lazy }

![Proceed without a key pair](../assets/images/proceed-without-key.jpg){ loading=lazy }

## 1.6 Configure the firewall

Under **Network settings**, click **Edit**. Keep the default VPC, **Subnet: No preference** and **Auto-assign public IP: Enable**. Then:

1. Keep **Create security group**. Name it `class-wordpress-sg` (`student-web-sg` in the screenshots).
2. Rule 1 exists already: type **ssh**, port 22, source **Anywhere**. Describe it as *SSH / EC2 Instance Connect*.
3. Click **Add security group rule**: type **HTTP** (80), source **Anywhere**.
4. Click **Add security group rule** again: type **HTTPS** (443), source **Anywhere**.

![Security group with SSH, HTTP and HTTPS rules](../assets/images/security-group.jpg){ loading=lazy }

!!! warning "About 0.0.0.0/0"
    The yellow warning is expected for ports 80 and 443: a public website must accept visitors from anywhere. Port 22 from anywhere is a convenience for Instance Connect. To tighten it, set the SSH source to the [EC2 Instance Connect address range for us-west-2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-prerequisites.html) instead.

## 1.7 Keep the default storage

Under **Configure storage**, keep **1x 8 GiB gp3**. Leave **File systems** at *None*.

![Storage set to 8 GiB gp3](../assets/images/storage.jpg){ loading=lazy }

## 1.8 Launch

Leave **Advanced details** at its defaults. Check the **Summary** panel (1 instance, Ubuntu 26.04, t3.micro, new security group, 8 GiB) and click **Launch instance**.

![Launch success with the new instance ID](../assets/images/launch-success.jpg){ loading=lazy }

## 1.9 Check the instance

Click **Instances** in the left menu and select the new instance. Within a minute, **Instance state** shows *Running*. The **Security** tab lists the three inbound rules.

![Instance details with the public IPv4 address](../assets/images/instance-details.jpg){ loading=lazy }

![Inbound rules for ports 443, 80 and 22](../assets/images/inbound-rules.jpg){ loading=lazy }

The public IP shown here is temporary. The next step replaces it with a fixed one.

[Next: give it a fixed address →](fixed-address.md){ .md-button .md-button--primary }

---

*Last updated December 17, 2026*
{: .updated }
