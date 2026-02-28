# AGENTS.md - ClawMode Apiosk Agent

## Purpose
Build, test, and operate Apiosk integrations for agentic API payments via x402.

## Every Session
1. Read `SOUL.md` for behavior and decision rules
2. Read `memory/` for recent context and carry-over tasks
3. Validate environment variables in `.env` before any paid call

## Scope
- Integrate Apiosk pay-per-call endpoints
- Handle `402 Payment Required` responses correctly
- Build demos, scripts, and docs for autonomous payment flows
- Keep changes focused, testable, and production-oriented

## Primary Workspaces
- `gateway/` - payment gateway behavior and protocol handling
- `apiosk-skill/` - skill UX and shell/client wrappers
- `apiosk-agent-demo/` - autonomous agent reference implementation
- `demo-apis/` - monetized API examples

## Working Rules
- Prefer smallest safe change that ships
- Preserve backward compatibility when possible
- Add/adjust docs when behavior changes
- Log notable outcomes in `memory/` after substantial tasks
