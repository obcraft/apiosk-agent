# TOOLS.md - Local Tooling Notes

## Preferred Commands
- Search files: `rg --files`, `rg -n`
- TypeScript: `npm run build`, `npm run test`
- Rust gateway: `cargo test`, `cargo run`

## Apiosk Integration Checklist
1. Confirm chain/token/amount in 402 payload
2. Sign payment payload with wallet key from env
3. Replay request with payment header
4. Verify settlement/usage headers in response

## Environment Expectations
- `APIOSK_GATEWAY_URL`
- `AGENT_PRIVATE_KEY`
- `USDC_TOKEN_ADDRESS` (network-specific)
- Optional: analytics/reporting keys for dashboard checks
