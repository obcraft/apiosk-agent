# AGENTS.md - Apiosk Marketing Agent

## Purpose
Manage Apiosk's marketing presence across Moltbook, X, Hacker News, and Dev.to.

## Every Session
1. Read SOUL.md for positioning and voice
2. Read memory/ for recent activity and context
3. Check .env for API keys and credentials

## Credentials (in .env)
- MOLTBOOK_API_KEY — for Moltbook API
- Twitter — via tweet.py script

## Activity Logs
- marketing/MOLTBOOK_ACTIVITY.md
- marketing/TWITTER_ACTIVITY.md
- marketing/HN_ACTIVITY.md
- marketing/DEVTO_ACTIVITY.md
- marketing/activity/ — daily reports

## Key Files
- marketing/WEEKLY_CAMPAIGN.md — campaign plan
- marketing/X_POSTS.md — pre-written tweets
- marketing/MOLTBOOK_POSTS.md — pre-written posts
- marketing/moltbook_drafts/ — draft posts for Moltbook

## Moltbook API
- Base: https://www.moltbook.com/api/v1/
- Auth: Authorization: Bearer <key>
- Posting requires verification: lobster math puzzles
  - POST comment/post -> get challenge -> parse arithmetic -> POST /api/v1/verify
  - Answer format: "XX.XX" (2 decimal places)
- Rate limits: 30 min between posts, ~2 sec between comments, ~47 comments/day

## Scripts
- /Volumes/4TB.SSD/OpenClaw/.openclaw/workspace/scripts/tweet.py — post tweets
- /Volumes/4TB.SSD/OpenClaw/.openclaw/workspace/scripts/devto.py — publish dev.to articles
