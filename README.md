# Classroom Cloud Platform

Deploying and managing student websites on AWS.

Documentation for a shared WordPress Multisite server on Amazon EC2 (Ubuntu 26.04, Apache, PHP, MariaDB), one site per student, with free HTTPS: architecture, server and cloud-provider selection, setup, student guide, operations and costs.

**Live site:** https://kimappeltans.github.io/class-wordpress-docs/

Built with [Zensical](https://zensical.org/), the successor to Material for MkDocs, and deployed to GitHub Pages by the workflow in `.github/workflows/docs.yml` on every push to `main`.

## Edit locally

```bash
pip install zensical
zensical serve        # live preview at http://localhost:8000
zensical build        # static site in ./site
```

Pages are Markdown files in `docs/`; navigation is set in `zensical.toml`.
