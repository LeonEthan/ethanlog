<img src="static/favicon.svg" width="64" height="64" alt="">

# Ethan's Log

Personal blog built with [Hugo](https://gohugo.io/) and [PaperMod](https://github.com/adityatelange/hugo-PaperMod), styled after [Lil'Log](https://lilianweng.github.io/).

## Quick Start

### 1. Preview locally

```bash
hugo server -D
```

Then open http://localhost:1313/ in your browser. (`-D` includes posts marked `draft: true`.)

### 2. Create a new post

```bash
hugo new content posts/2026-12-07-my-first-post/index.md
```

Put images for the post in the same folder (`posts/2026-12-07-my-first-post/`) and reference them with relative paths, e.g. `![caption](diagram.png)`. When ready to publish, change `draft: true` to `draft: false`.

### 3. Customize your site

Edit `hugo.yml` to update:
- `baseURL`: your GitHub Pages or custom domain URL
- `title`, `params.author`, `params.description`
- `params.homeInfoParams`: homepage welcome title and bio
- `params.socialIcons`: GitHub, X/Twitter, email, RSS links

### 4. Build static site

```bash
hugo --gc --minify
```

### 5. Deploy to Cloudflare Pages

```bash
npm run deploy
# Or manually:
hugo --gc --minify && npx -y wrangler pages deploy public --project-name ethanslog --branch main --commit-dirty=true
```

Live URL: https://ethanslog-66e.pages.dev/

### 6. (Optional) Deploy to GitHub Pages

1. Push this repository to GitHub (for a user site, name the repo `<your-username>.github.io`).
2. In your GitHub repo settings, go to **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**.
3. Every push to `main` automatically runs `.github/workflows/deploy.yml` and publishes your blog.
