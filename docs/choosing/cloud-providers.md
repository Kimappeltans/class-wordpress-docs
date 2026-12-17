---
title: Comparing cloud providers
---

# Comparing cloud providers

Kim Appeltans
{: .byline }

For a 2 GB server, enough for a standard class of about 15 to 40 students editing at once, every major provider costs between about **$12 and $20 a month**, and Oracle offers one free. Price alone does not decide it: this platform uses **AWS EC2** because the course teaches the cloud skills employers ask for, and the extra few dollars a month buy that.

## Price for a 2 GB class server

One shared Linux server with **2 GB of memory**, running all month. Prices are list prices in US regions, checked in December 2026.

| Provider | Product and plan | Memory | Price per month | What the price includes |
|---|---|---|---|---|
| **Amazon Web Services** | EC2 `t3.small` | 2 GiB | **$19.47** ($15.18 server + $3.65 IPv4 + $0.64 disk) | Server only; IP address and disk billed separately |
| Amazon Web Services | Lightsail Small | 2 GB | $12.00 | Static IP, 60 GB SSD, 3 TB transfer |
| Microsoft Azure | B1ms (burstable) | 2 GiB | $15.11 server | Server only; disk and public IP extra |
| Google Cloud | `e2-small` | 2 GB | $12.23 server | Server only; disk and external IP extra |
| DigitalOcean | Basic Droplet | 2 GB | $12.00 | IPv4, 50 GB SSD, 2 TB transfer |
| Akamai (Linode) | Linode 2 GB (shared CPU) | 2 GB | $12.00 | IPv4, 50 GB SSD, 2 TB transfer |
| Hetzner | Shared vCPU plans | from 2 GB | from about €6 (EU); about 20% more in US locations | IPv4, SSD, traffic |
| Oracle Cloud | Always Free Ampere A1 (Arm) | up to 24 GB | $0 within the free limits | Up to 4 Arm cores and 24 GB, 200 GB block storage |

Sources: [AWS EC2 pricing](https://aws.amazon.com/ec2/pricing/on-demand/), [Lightsail bundles](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-bundles.html), [Azure B-series prices](https://www.azurespeed.com/AzureVmPricing/Series/BS), [Google e2-small](https://www.economize.cloud/resources/gcp/pricing/compute-engine/e2-small/), [DigitalOcean Droplets](https://www.digitalocean.com/pricing/droplets), [Akamai shared CPU plans](https://linode.com/products/nanodes), [Hetzner Cloud](https://www.hetzner.com/cloud/), [Oracle Always Free resources](https://docs.oracle.com/iaas/Content/FreeTier/resourceref.htm). Provider prices change often; confirm on each page before you budget.

!!! warning "Compare like with like"
    The big three (AWS, Azure, Google) quote the **server alone**; disk, public IP address and outbound traffic are separate line items. DigitalOcean, Linode, Lightsail and Hetzner quote a **bundle** that already includes them. A $12 bundle and a $12 server are not the same price.

## How the providers differ

| | AWS (EC2) | Azure | Google Cloud | Lightsail, DigitalOcean, Linode | Hetzner | Oracle Cloud |
|---|---|---|---|---|---|---|
| Type | Hyperscaler IaaS | Hyperscaler IaaS | Hyperscaler IaaS | Developer VPS | Budget VPS | Hyperscaler IaaS |
| Billing | Per second, per resource | Per second, per resource | Per second, per resource | Flat monthly cap, billed hourly | Flat monthly cap, billed hourly | Per second; generous free tier |
| Stopping saves money | Yes, server charge stops | Yes, when deallocated | Yes | No on Lightsail: a stopped instance is still billed; delete it to stop paying | No: billed until deleted | Yes |
| Range of other services | Widest | Very wide | Very wide | Narrow (servers, databases, storage) | Narrow | Wide |
| Skills transfer to industry jobs | High | High | High | Medium | Low to medium | Medium |
| Console difficulty for beginners | High | High | Medium | Low | Low | High |
| US data centers | Many | Many | Many | Several | Ashburn (VA) and Hillsboro (OR) | Several |

## How to select one over another

Pick the row that matches your main goal.

| If your main goal is | Choose | Because |
|---|---|---|
| Teaching cloud skills employers ask for | **AWS EC2**, Azure or Google Cloud | These are the platforms the major cloud certifications cover; the concepts (instance types, security groups, IAM, regions) transfer to jobs |
| The lowest predictable bill, little admin | Lightsail, DigitalOcean or Linode | One flat price includes IP, disk and traffic; simple dashboards |
| The most server for the money | Hetzner | Lowest price per GB of memory; fewer locations and services |
| Zero cost | Oracle Always Free | Free Arm servers within fixed limits; the console is complex and free capacity is not always available in every region |
| A campus already on Microsoft 365 or Google Workspace | Azure or Google Cloud | Single sign-on and billing through existing agreements |
| Student credits | Check each provider's education program | AWS, Azure, Google, DigitalOcean and others offer academic credits; terms change each year |

## Scoring the options for this course

A weighting for a course that teaches web deployment. Scores are 1 (poor) to 5 (best).

| Criterion | Weight | AWS EC2 | Lightsail | Azure | Google Cloud | DigitalOcean / Linode | Hetzner | Oracle Free |
|---|---|---|---|---|---|---|---|---|
| Industry relevance of skills | 35% | 5 | 3 | 5 | 4 | 3 | 2 | 3 |
| Monthly cost | 25% | 3 | 4 | 3 | 4 | 4 | 5 | 5 |
| Ease for beginners | 20% | 2 | 5 | 2 | 3 | 5 | 4 | 1 |
| Saves money when stopped | 10% | 5 | 1 | 5 | 5 | 1 | 1 | 5 |
| Room to grow (databases, backups, scaling) | 10% | 5 | 3 | 5 | 5 | 3 | 2 | 4 |
| **Weighted score** | | **3.90** | **3.45** | **3.90** | **4.00**\* | **3.45** | **3.05** | **3.40** |

\* Google Cloud scores slightly higher on paper because its console is gentler and its small machines are cheaper, and Azure ties with AWS. We still chose AWS: it is the platform most course materials, tutorials and the AWS Academy curriculum are built on, and switching would cost students more time than the score difference is worth. For your own course, change the weights and the answer can change; that is the point of the table.

## Why this platform uses AWS EC2

1. **Skills.** Launching EC2 teaches regions, AMIs, instance types, security groups, Elastic IPs and SSH, concepts that carry straight into cloud jobs and certifications.
2. **Cost control.** Per-second billing and stop/start: running only during class costs under $5 a month, which flat-rate VPS plans cannot match.
3. **One account for what comes next.** Backups (EBS snapshots), a managed database (RDS), a CDN (CloudFront) and load balancing are all in the same console.
4. **The cost difference is small.** About $7 a month more than the cheapest bundle at this size.

**When we would pick something else:** a course that only needs WordPress, not servers, would use Lightsail or DigitalOcean for their simplicity; a course with no budget at all would use Oracle Always Free and accept the harder console.

## Related pages

- [Comparing WordPress platforms](wordpress-platforms.md): a university's own WordPress service, education vendors and managed WordPress, scored on security, sign-in and support
- [EC2 instance types](ec2-instance-types.md): choosing the server size

---

*Last updated December 17, 2026*
{: .updated }
