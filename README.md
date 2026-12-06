# GHA Token Test

Testing GitHub App installation tokens for posting comments on fork PRs.

## Purpose

This repository tests whether GitHub App installation tokens can:

1. Authenticate successfully under `pull_request` event
2. Read PR data
3. **Write comments on fork PRs** (the key question)

## Test Workflow

See `.github/workflows/test-app-token.yml`

## Checklist Configuration

See `.github/checklist.yml` for the checklist patterns being tested.

## Related

- Tracking ticket: poo#211314
- Research: tasks/241_alternatives_to_pull_request_target.md

## Test Change

This is a test change to trigger the workflow.
