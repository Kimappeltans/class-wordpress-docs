---
title: 3. Stop and clean up
---

# Lesson 3: Stop and clean up

Kim Appeltans
{: .byline }

A running server bills every hour, even when nobody visits it. In this lesson you learn the three states a server can be in and how to delete it cleanly.

## Stop, start or terminate

All three are under **Instances** → select your instance → **Instance state**.

| Action | What happens | What you pay |
|---|---|---|
| **Stop instance** | The server shuts down; the disk and database are kept | Disk only, about $0.64 a month. The public IP is released and changes when you start again. |
| **Start instance** | It boots with everything as you left it; the setup script does not run again | Compute and public IP again, from the moment it starts |
| **Terminate (delete) instance** | The server and its disk are deleted for good, including every message | Nothing |

## Save your data before you delete

To keep the messages, export the database first, in the server's terminal:

```bash
sudo mysqldump classapp > classapp.sql
```

Then download it, or copy its contents somewhere safe.

## Delete everything

1. **Instance state → Terminate (delete) instance**, and confirm.
2. When the instance shows *Terminated*, go to **Network & Security → Security Groups**, select `web-<yourname>-sg` and choose **Actions → Delete security groups**. It costs nothing, but keeps the account tidy.

## What it cost

| Scenario | Per month |
|---|---|
| Running all month (730 hours): compute $7.59 + public IPv4 $3.65 + 8 GB disk $0.64 | $11.88 |
| Running 40 hours (about 10 hours a week), stopped the rest | $1.26 |
| Stopped all month (disk only) | $0.64 |
| Terminated | $0 |

On-demand prices for `us-west-2`, December 2026. The AWS Free Tier, where an account still has it, covers 750 hours a month of `t3.micro` and of public IPv4: one server running all month.

## What you built

You launched a virtual machine, opened exactly the ports a website needs, used a first-boot script to install a full LAMP stack, and served a page that reads and writes a database. You also kept the database password out of the web folder, and the page uses prepared statements against SQL injection and escapes all output against script injection.

## Next steps

- **Host a whole class on one server:** [Set up a class server](../instructor/index.md), with a separate WordPress site and free HTTPS for every student
- **Compare approaches by class size:** [Class sizes compared](../choosing/class-sizes.md)
- **Understand the design:** [How it works](../architecture.md)

---

*Last updated December 17, 2026*
{: .updated }
