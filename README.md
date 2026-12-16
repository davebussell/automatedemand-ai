# automatedemand-ai
automatedemand.co landing site (GitHub Pages)

Deploys: Netlify project automatedemand-co (manual, Netlify MCP upload of a clean git archive of main; the siteId is in .netlify/state.json). Not git-linked: a push does not deploy. GA4 and Clarity tags are in index.html itself.
- 2026-12-16 (UTC; the 2026-12-15 llms.txt run): deploy 6b21daa90e96af7c32d9fd71 from commit 73d3a0c: added /llms.txt (a plain map of the site for AI assistants). Deployed from a git archive of main with README.md, CNAME and .netlify/ left out, so /README.md is no longer served (it now 301s to / by its own _redirects rule) and /CNAME 301s too. Checked live: /llms.txt 200 text/plain, equal to the file; home equals index.html; www 301s to the apex; 3 redirect rules and 1 header rule processed.
- 2026-12-15: deploy 6b20ba134a1ec5055660aa7e from commit de804a5: hero now opens "Built for B2B demand generation leaders who own pipeline across paid search, paid social and the hand-off to sales." and the meta description leads with that audience. Title and URLs unchanged.
- 2026-12-06: deploy 6b15c21b6d5c71a0cf9c954f from commit 29159fd (move to the .co domain).
