# x402 Agent Economy CFO Dashboard — n8n & MCP Starter Template

Live Base Mainnet USDC wallet balance & x402 agent settlement monitor. Queries Base RPC (balanceOf) and live x402 organic revenue leaderboards with wash-trading detection. MCP-ready.

**Try it live on Apify Store**: [x402 Agent Economy CFO Dashboard](https://apify.com/gaussien/x402-agent-economy-cfo-12062019)

## 1. Import into n8n (30 seconds)
1. Download `n8n-workflow.json` from this repository.
2. In **n8n**, click **Import from File** and set your `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` environment variables.
3. Enable the schedule to receive automated alerts.

## 2. Use with AI Agents (Claude / Cursor via Apify MCP)
Add Apify MCP Server (`https://mcp.apify.com/`) to your AI client and call this Actor directly in one tool call:
- Actor URL: https://apify.com/gaussien/x402-agent-economy-cfo-12062019

## 3. Run via CLI / cURL
```bash
export APIFY_TOKEN='apify_api_...'
bash run_example.sh
```
