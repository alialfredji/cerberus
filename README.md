# Cerberus

Background workers that find Instagram profiles and posts and keep their data up to date, plus the AWS setup to run them.

- Second version of Cerberus, written in 2019.
- For anyone curious how a queue-based scraper was put together on AWS with Postgres and Docker.

Status: old, not maintained. Instagram has changed a lot since this was written, so the scrapers likely no longer work.

## How it works

- Each worker is a small Node.js service that takes jobs from a Postgres-backed queue ([fetchq](https://www.npmjs.com/package/fetchq)).
- Workers: `discovery`, `first-blood`, `profile-builder`, `profile-tracker`, `post-tracker`.
- A second Postgres database stores the results.
- An AWS CloudFormation stack creates the EC2 machines, disks, security groups and S3 buckets.
- Code is shipped to the machines through S3 and run with Docker Compose.

## Repo layout

- `cf-stack/`: CloudFormation templates and scripts to create or update the stack.
- `dk-stacks/`: Docker Compose setups for each machine (queue database, storage database, workers).
- `services/`: worker source code (`queue` and the newer `queue3`).
- `scripts/`: helper scripts for the stack, deploys and login.
- `.env`: example settings. Copy it to `.env.local` and fill in your own values.

## Docs

- [Operations](docs/operations.md): create and update the stack, deploy services, manage the Postgres machines and disks.
