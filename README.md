# docker-nodejs — Aliyun ACR mirror of official Node images

Mirror `docker.io/library/node:*` into our own Aliyun ACR so ACR-hosted
builds don't trip Docker Hub's anonymous pull rate limit (429).

## Why this exists

Aliyun ACR personal edition build machines share an egress IP. Docker Hub
allows 100 anonymous pulls / 6h per IP, so builds that begin with
`FROM node:22-alpine` fail intermittently with `429 Too Many Requests`.

This repo runs a GitHub Actions workflow on a fresh GHA runner (independent
IP) that pulls the official image, retags it, and pushes into our ACR.
ACR builds then `FROM <our-acr>/wilsonyang/node:22-alpine` and never
touch docker.io.

## Tags mirrored

| Source (docker.io) | Target (ACR) |
|---|---|
| `node:26-alpine` | `crpi-16a4wp336j22f4mt.ap-northeast-1.personal.cr.aliyuncs.com/wilsonyang/node:26-alpine` |
| `node:24-alpine` | `crpi-16a4wp336j22f4mt.ap-northeast-1.personal.cr.aliyuncs.com/wilsonyang/node:24-alpine` |
| `node:22-alpine` | `crpi-16a4wp336j22f4mt.ap-northeast-1.personal.cr.aliyuncs.com/wilsonyang/node:22-alpine` |
| `node:22-bookworm-slim` | `crpi-16a4wp336j22f4mt.ap-northeast-1.personal.cr.aliyuncs.com/wilsonyang/node:22-bookworm-slim` |

Add more in `.github/workflows/sync.yml` matrix.

## Triggers

- `push` to `main` (manual edit)
- `workflow_dispatch` (manual button)
- `schedule`: weekly cron (Sunday 02:00 UTC)

## Required GitHub secrets

| Secret | Where to get it |
|---|---|
| `ALIYUN_ACR_USERNAME` | ACR → 访问凭证 username |
| `ALIYUN_ACR_PASSWORD` | ACR → 访问凭证 password |

## How to refresh a tag manually

GitHub → Actions → "Sync Node images to Aliyun ACR" → Run workflow.
