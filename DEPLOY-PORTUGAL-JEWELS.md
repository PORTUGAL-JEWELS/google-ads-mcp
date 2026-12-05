# Portugal Jewels deployment

Branch `deploy` = Google's release tag plus two files: `tools_config.yaml`
(read-only: labels and assets tools off) and this note. Railway service
`google-ads-mcp` (project Mission Control) builds the upstream Dockerfile
from this branch.

To upgrade: `git fetch --tags upstream && git rebase <new tag>` on `deploy`,
push, Railway redeploys.

Environment (set on Railway, never in this repo):
GOOGLE_ADS_MCP_OAUTH_CLIENT_ID, GOOGLE_ADS_MCP_OAUTH_CLIENT_SECRET (a Web
OAuth client in Google Cloud project claude-code-488411, which holds the
Google Ads API access level), GOOGLE_ADS_MCP_BASE_URL (the public URL),
GOOGLE_ADS_MCP_JWT_SIGNING_KEY, GOOGLE_ADS_MCP_STORAGE_TYPE=filetree,
GOOGLE_ADS_MCP_STORAGE_PATH=/data (Railway volume),
GOOGLE_ADS_MCP_STORAGE_ENCRYPTION_KEY, GOOGLE_CLOUD_PROJECT.
