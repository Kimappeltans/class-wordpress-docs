---
title: Instructor guide
---

# Instructor guide

Kim Appeltans
{: .byline }

Setting up the class platform takes about 30 minutes and four tasks, done once at the start of the term.

| Step | Task | Time |
|---|---|---|
| 1 | [Launch the server](launch-server.md) on EC2 with Ubuntu | 10 min |
| 2 | [Give it a fixed address](fixed-address.md) with an Elastic IP | 3 min |
| 3 | [Install WordPress Multisite](install-wordpress.md) with one site per student | 10 min |
| 4 | [Hand out logins and manage students](manage-students.md) | 5 min |

## Getting started

You will need several things before you begin:

1. **An AWS account** where you can create EC2 instances, and a sign-in to the [AWS console](https://console.aws.amazon.com/).
2. **A class list**, or at least the number of students. Sites are named `student01`, `student02` and so on.
3. **About 30 minutes** without interruption; the setup script runs for 5 to 8 of them.
4. **An AWS Budgets alert** (recommended), so a forgotten server cannot run up a bill. See [Costs](../operations/costs.md#keep-costs-under-control).

No prior Linux experience is needed: every command is given in full and explained.

!!! tip "Pick one region"
    This guide uses **US West (Oregon), `us-west-2`**. Check the region name at the top right of the console before every step. EC2 resources only appear in the region where you created them.

---

*Last updated December 17, 2026*
{: .updated }
