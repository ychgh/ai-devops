# Copilot instructions

## Project context

This repository documents and provisions AWS EC2 development machines for ETL
work. Plan A uses a GPU and local LLMs; Plan B uses a CPU instance and cloud
LLMs; Plan C prioritizes Spot pricing and automatic shutdown. Each plan has
shell scripts under `scripts/`, a guide under `docs/`, and a TypeScript AWS CDK
stack under `cdk/lib/`. The CDK app instantiates all three stacks in
`cdk/bin/etltest-cdk.ts`.

## Making changes

- Inspect the relevant plan's scripts, CDK stack, and guide before changing
  behavior. Keep related examples and documentation accurate, but do not assume
  the shell and CDK implementations are identical.
- Preserve the distinction between stopping and terminating instances, including
  EBS data retention, Spot interruption behavior, Elastic IPs, alarms, and
  cleanup. Clearly describe changes that can cause data loss or ongoing charges.
- Treat prices as estimates, not guarantees; identify assumptions such as
  region, instance type, usage hours, storage, and Spot pricing when updating
  cost examples.
- Do not add credentials, private keys, account IDs, or real user state to the
  repository. Prefer least-privilege IAM, restricted network access, and SSH
  tunnels rather than publicly exposing services. Do not copy existing broad
  SSH ingress or disabled host-key checking as a security recommendation.
- Shell scripts use Bash and `set -euo pipefail`. Quote expansions, report
  failures, and preserve the existing command-line options, environment
  overrides, per-plan state files, and confirmation before destructive actions
  unless the task explicitly changes them. Consider partial failures and cleanup
  when adding AWS operations.
- CDK code uses TypeScript strict mode and `aws-cdk-lib` v2. Follow the
  existing stack and props patterns, keep resource defaults and outputs
  intentional, and assess replacements and cost/security implications of
  infrastructure changes.

## Validation

- For changed shell scripts, run `bash -n` on each changed script. Use ShellCheck
  when available and add focused tests with mocked AWS/SSH commands for
  behavior changes; do not launch real resources as a test.
- For CDK changes, from `cdk/` run `npm install` if dependencies are missing,
  then `npm run build`. Add focused CDK assertion tests for changed resource
  behavior where practical. `npm run synth` may require AWS credentials and
  live default-VPC/AMI lookups; report if it cannot be run.
- Never run deployment, bootstrap, launch, stop, teardown, or destroy commands
  against an AWS account without explicit user authorization. These commands
  can incur charges or destroy data.
