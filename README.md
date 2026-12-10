# Fields of Green for All: homepage concept

A speculative homepage concept by madebystef. Not the live website, and blocked from search engines.

Built with Astro. `npm install`, then `npm run dev` to work locally, `npm run build` to output `dist/`.

Deploys on Cloudflare Workers (static assets, set up in `wrangler.jsonc`). In the Cloudflare dashboard: Workers & Pages, Create, Import a repository, pick `fogfa`. Build command `npm run build`, deploy command `npx wrangler deploy`. Every push to `main` redeploys.
