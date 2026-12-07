# Portfolio: deploy guide

Static site (HTML/CSS/JS, no build step, no dependencies). Hosts free on Cloudflare Pages.

## 1. Configure
Edit `site.config.js`: Discord username, email, Telegram username, projects, skills.

## 2. Contact form (free)
1. Go to web3forms.com, enter your email, receive an access key.
2. Paste it into `web3formsKey` in `site.config.js`. The key is public by design; it only lets people email *you*.
3. Send a test message from the live site.

## 3. Deploy on Cloudflare Pages
1. Push this folder to a GitHub repo.
2. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git.
3. Build command: *(leave empty)*. Build output directory: `/` (root). No environment variables are needed.
4. Deploy. Every push to `main` redeploys automatically.
5. Custom domain: Pages project > Custom domains > Set up a domain.

`404.html` is served automatically for unknown URLs. Add a project image by setting `image` to a file path (e.g. `/img/hellcord.webp`), ideally WebP at ~1280px wide.
