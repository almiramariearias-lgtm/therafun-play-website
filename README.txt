THERAFUN PLAY — PREVIEW DEPLOYMENT

This bundle deploys the embedded-Google-Form website to the PREVIEW Worker named `therafunplay`.
It does NOT target `therafunplay2025`. Keep the live 2025 Worker unchanged until preview testing is complete.

Requirements: a computer (Windows/macOS/Linux), Node.js installed, and access to the Cloudflare account.

Steps:
1. Extract this ZIP to a folder.
2. Open Terminal (macOS/Linux) or PowerShell (Windows) in that extracted folder.
3. Run: npx wrangler@latest deploy
4. If prompted, allow Wrangler to open the browser and log in to Cloudflare.
5. Confirm the deployment target is `therafunplay` (not `therafunplay2025`).
6. After deployment, open https://therafunplay.therafunplay.workers.dev/ and test the site and embedded form.

Do not change the Worker name in wrangler.jsonc to `therafunplay2025` until the preview is approved.

