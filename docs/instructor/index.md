---
title: Instructor guide
---

# Instructor guide

Setting up the class platform takes about 30 minutes and four tasks, done once at the start of the term.

| Step | Task | Time |
|---|---|---|
| 1 | [Launch the server](launch-server.md) on EC2 with Ubuntu | 10 min |
| 2 | [Give it a fixed address](fixed-address.md) with an Elastic IP | 3 min |
| 3 | [Install WordPress Multisite](install-wordpress.md) with one site per student | 10 min |
| 4 | [Hand out logins and manage students](manage-students.md) | 5 min |

## Before you start

- [x] An AWS account where you can create EC2 instances
- [x] Signed in to the [AWS console](https://console.aws.amazon.com/)
- [x] The number of students and how you want to name their sites (the default is `student01` to `student20`)
- [ ] An AWS Budgets alert, so a forgotten server cannot run up a bill (recommended)

!!! tip "Pick one region"
    This guide uses **US West (Oregon), `us-west-2`**. Check the region name at the top right of the console before every step. EC2 resources only appear in the region where you created them.
