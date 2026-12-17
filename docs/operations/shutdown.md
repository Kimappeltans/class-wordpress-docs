---
title: Stop and shut down
---

# Stop and shut down

Kim Appeltans
{: .byline }

## Between classes: stop the server

A stopped server keeps every site, user and database row and costs only its disk and Elastic IP, about $4.29 a month.

1. **Instances** → select the server → **Instance state → Stop instance**.
2. To bring it back: **Instance state → Start instance**. The Elastic IP keeps every address the same.

While it is stopped, students cannot reach their sites or dashboards.

## End of term: back up, then delete

### 1. Back up (optional)

Export each student's site from their own dashboard with **Tools → Export → All content**, or take a full backup in the terminal:

```bash
sudo mysqldump wordpress | gzip > ~/wordpress-db.sql.gz
sudo tar czf ~/wordpress-files.tar.gz -C /var/www wordpress
```

Then download the files, or create an EBS snapshot: **Elastic Block Store → Volumes** → select the volume → **Actions → Create snapshot**.

### 2. Terminate the server

**Instances** → select the server → **Instance state → Terminate (delete) instance**. The server and its disk are deleted permanently, including every student site.

### 3. Release the Elastic IP

**Elastic IPs** → select the address → **Actions → Release Elastic IP addresses**. An Elastic IP that is no longer attached keeps costing $0.005 per hour until you release it.

### 4. Delete the security group

**Network & Security → Security Groups** → select `class-wordpress-sg` → **Actions → Delete security groups**.

!!! success "Nothing left running"
    After these four steps the class platform costs nothing. Check **Billing → Bills** the following month to confirm.

---

*Last updated December 17, 2026*
{: .updated }
