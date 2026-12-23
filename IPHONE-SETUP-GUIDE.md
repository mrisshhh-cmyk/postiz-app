# Postiz setup notes for this fork

This guide is for the personal fork `mrisshhh-cmyk/postiz-app`. It does not change the Brothers of the Valley website or its repository.

## What this repository contains

Postiz is a self-hosted, full-stack social media scheduler. The repository's Docker Compose setup includes the Postiz app, PostgreSQL, Redis, and Temporal services. A GitHub fork by itself is source code; it is not a running Postiz website.

## Important: cost and device limits

- The source code is open source under AGPL-3.0.
- Self-hosting is not automatically free: you need a machine/server with enough memory, CPU, disk, and persistent storage. A hosted server may charge.
- An iPhone browser cannot run this Docker stack locally.
- A free temporary development environment may be useful for testing, but it should not be treated as reliable permanent hosting.
- Do not enter payment details or create a paid server unless you have deliberately chosen to spend money.

## Before deployment

1. Choose a host that explicitly supports Docker Compose and persistent volumes.
2. Check its free-tier limits and confirm the full stack fits before deploying. Do not assume a free tier can run it.
3. Set `MAIN_URL`, `FRONTEND_URL`, and `NEXT_PUBLIC_BACKEND_URL` to the final public HTTPS address. The sample Compose file uses localhost values for local development and must not be deployed unchanged to a public server.
4. Generate a unique, strong `JWT_SECRET`.
5. Configure persistent storage and backups for the database, Postiz config, and uploaded media.
6. Keep all secrets out of GitHub. Use the host's private environment-variable/secrets settings. Never commit OAuth secrets, API keys, passwords, or access tokens.
7. Social publishing requires developer credentials and OAuth configuration for each platform. Blank provider settings in the sample Compose file do not connect Instagram, Facebook, or YouTube automatically.

## Safe first test

- Start with the official Quick Start guide: https://docs.postiz.com/quickstart
- Use a private test account and draft posts first.
- Verify login, media upload, scheduling, and timezone before connecting public channels.
- Do not enable public publishing until the correct social accounts and permissions have been checked.

## Planned creator workflow

1. Use yt-dlp to download media you are allowed to use.
2. Use ClipsAI to identify and prepare short clips.
3. Use Postiz to organize, schedule, and publish the finished posts.

Postiz does not replace the video-editing step. It is the scheduling and publishing stage.

## Scope protection

Only this Postiz fork is in scope. Do not connect this setup to, edit, deploy, or change the production Brothers of the Valley website, its GitHub repository, Render service, or Cloudflare settings.
