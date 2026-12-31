# aws-bootstrap

One-time AWS account setup that other repos need before GitHub Actions can deploy them:
GitHub's OIDC provider and one deploy role per repo. No access keys.

This repo is public, so never commit keys, passwords or other secrets.

## Changing it

`main` only changes through a pull request. Deploy by hand after merging; no pipeline deploys
this repo, so nothing can widen its own permissions.
