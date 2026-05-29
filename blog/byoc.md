---
author: Nikhil Rao
date: 2026-05-29
title: "Reflex BYOC: Deploy to Your Own Cloud"
title_tag: "Reflex BYOC: Deploy to Your Own AWS, GCP, or Azure Account"
description: "The reflex cloud deploy command now works against your own AWS, GCP, or Azure account. Everything stays inside your perimeter."
image: /blog/byoc.webp
tag: Cloud
meta: [
    {"name": "keywords", "content": "reflex byoc, bring your own cloud, deploy reflex aws, deploy reflex gcp, deploy reflex azure, reflex enterprise, self-hosted reflex deployment, cloud run, ecs, azure container apps, python app deployment"},
]
---

```python exec
import reflex as rx
```

## Deploy Reflex apps to your own AWS, GCP, or Azure account

Deploying an internal app, especially at large companies, runs through a set of obstacles that typically have little to do with the app:

- Security review, with a list of approved services and a longer list of vendors they won't onboard
- Procurement, which has already picked the cloud
- Legal and data residency policies that dictate where the workload is

A working product and clean engineering aren't enough on their own. If the deployment target isn't approved, the app doesn't ship.

Reflex Cloud has been one command from a Python file to a live app, but the app runs on our infrastructure, which is a non-starter for teams whose cloud is fixed by policy.

The alternative has been to build the deploy yourself on Cloud Run, ECS, or Container Apps. Doable, but it's its own engineering project: Dockerfile, build pipeline, registry, runtime config, IaC, ongoing maintenance. The team ends up rebuilding the parts of Reflex Cloud that aren't about Reflex.

Today the same `reflex cloud deploy` command works against your cloud:

```bash
reflex cloud deploy --aws
reflex cloud deploy --gcp
reflex cloud deploy --azure
```

Everything happens inside your account. The build runs on your cloud's builders, the image gets pushed to your internal registry, and the app runs on your managed runtime. Reflex doesn't need standing credentials into your account to operate it, and nothing about the app or its data crosses out of your perimeter.

## What deploys where

The deploy command does what an experienced platform engineer would do by hand, in a single step. It authenticates through your existing cloud CLI (`aws`, `gcloud`, or `az`), and from there everything runs under your credentials. It builds the container image with your cloud's native builders, pushes the image to your internal artifact registry, and deploys the app to the cloud's managed runtime: Cloud Run on GCP, ECS on AWS, Container Apps on Azure.

The Reflex Cloud workflow your team already uses stays the same. App lifecycle, autoscaling, environment variables, and the deploy CLI behave the way they always have. The only thing that changes is where the container ends up running.

## How the deploy command works

Running `reflex cloud deploy --aws` (or `--gcp` or `--azure`) kicks off a short interactive flow. The CLI first checks that the cloud's own CLI is installed and that you're logged in, and walks you through `aws configure`, `gcloud auth login`, or `az login` if you're not. From there it pulls the latest Reflex Cloud config for your app and prompts you for any flags it needs.

Before anything actually runs, it prints the exact build and deploy commands it's about to execute and asks for approval. On approval, it builds the image, pushes to your registry, and deploys to the managed runtime. The final output is the URL of the live app, running in your own account. The whole flow takes about three minutes the first time, and under a minute on subsequent deploys.

## What's in scope today

BYOC is generally available on AWS, GCP, and Azure for Reflex Enterprise customers starting today. It supports:

- Reflex apps on Cloud Run, ECS, and Container Apps
- Authentication through your existing cloud CLI
- The standard set of Reflex Cloud configuration flags

If you're on Reflex Enterprise, update the CLI and run `reflex cloud deploy --<cloud>`. Docs at [reflex.dev/docs](https://reflex.dev/docs).

If you're not, [reflex.dev/pricing](https://reflex.dev/pricing) has the comparison and a demo link.
