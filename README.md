# aws-bootstrap

One-time AWS account setup that other repos need before GitHub Actions can deploy them:
GitHub's OIDC provider and one deploy role per repo. No access keys.

This repo is public, so never commit keys, passwords or other secrets.

## Changing it

`main` only changes through a pull request. Deploy by hand after merging; no pipeline deploys
this repo, so nothing can widen its own permissions.

## Deploy

In the AWS console, pick the Sydney region (ap-southeast-2), then CloudFormation > Create stack >
upload `github-deploy-roles.yaml`. Name it `aws-bootstrap` and acknowledge the named IAM resources. If the
account already has GitHub's OIDC provider, set `CreateOidcProvider` to `false`.

The region matters: the role's permissions are limited to the region the stack is created in.
The repo using a role also needs SAM's `aws-sam-cli-managed-default` stack to exist there already
(any earlier `sam deploy` with `resolve_s3` creates it).

## Adding a repo

Copy the `CommuteViewDeployRole` block and change the names, the stack and function prefix, and the
`sub` value. `gh api repos/OWNER/REPO/actions/oidc/customization/sub` shows the repo's prefix.
