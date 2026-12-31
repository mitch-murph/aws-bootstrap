# aws-bootstrap

The IAM roles and policies for my AWS account, mainly the roles other repos use to deploy from
GitHub Actions. Each file in `stacks/` is its own CloudFormation stack, deployed on merge to `main`.

This repo is public, so never commit keys, passwords or other secrets.

**This pipeline is effectively admin on the account**, since it can create any role or policy.
Read pull requests here carefully, especially from anyone else.

## Adding a project

Copy `stacks/commute-view-deployment-role.yaml` to `stacks/<project>-deployment-role.yaml`, change the names, the stack and function
prefix, and the `sub` value, then merge a pull request. It deploys as `aws-bootstrap-<project>-deployment-role`.
`gh api repos/OWNER/REPO/actions/oidc/customization/sub` shows the repo's prefix.

Deleting a file does not delete its stack; delete that in the CloudFormation console.

## First-time setup (once)

The pipeline's own role is in the template, so the first deploy is by hand:

1. In the AWS console, pick Sydney (ap-southeast-2), then CloudFormation > Create stack > upload
   `stacks/aws-bootstrap-deployment-role.yaml`. Name it `aws-bootstrap` and acknowledge the named IAM resources. If the account
   already has GitHub's OIDC provider, set `CreateOidcProvider` to `false`.
2. Copy the `BootstrapDeployRoleArn` output into this repo's Actions variable `AWS_DEPLOY_ROLE_ARN`.

If a change ever breaks the pipeline's own permissions, update the stack in the console.
