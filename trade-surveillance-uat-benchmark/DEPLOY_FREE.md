# $0.00 Deployment Guide — Open Trade Surveillance Control-Testing (UAT) & Market-Abuse Benchmark Lab

1. **GitHub Pages ($0.00):** Copy this folder into a public repo (`gh-pages` branch or `docs/` folder) and enable GitHub Pages.
2. **Cloudflare Pages ($0.00):** Run `npx wrangler pages deploy . --project-name trade-surveillance-uat-benchmark` on the Cloudflare Free Tier.
3. **Verify AI Search Discovery:** Confirm `/llms.txt`, `/.well-known/agent-tools.json`, `/robots.txt`, and `schema.org` JSON-LD load with HTTP 200.
4. **Payouts:** Update your public EVM/Solana or GitHub Sponsors address in Booly Ventures (`/apps/ventures/`) before deploying.
