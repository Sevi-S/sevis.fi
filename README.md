# sevis.fi

[sevis.fi](https://sevis.fi) — personal website. Deployed automatically to Hetzner VPS via GitHub Actions on push to `main`.

## Structure

```
html/
├── index.html          # Front page: CV
├── terminal.css        # Terminal theme (nav, typography, mobile)
├── site.css            # Site styling on top (flare, chips, cards, @font-face)
├── fonts/              # Self-hosted Fira Code (SIL OFL, see OFL.txt)
├── game/index.html     # Game landing page (poster style, own inline CSS)
└── devlog/
    ├── index.html      # Devlog page (blog posts in <article> tags)
    └── healbot-screenshot.png
design/
└── game-landing/       # Landing page variants (neon, poster, sunrise). Not deployed.
nginx/
└── sevis.fi.conf       # nginx server block (TLS via Certbot)
.github/workflows/
└── deploy.yml          # CI/CD pipeline
```

## How to Update

### Add a devlog post

Each project has its own page under `html/devlog/<project>/index.html`.

1. Open the project's page and add an `<article>` block with an `<h2>` title.
2. Update the post count on the project's card in `html/devlog/index.html`.
3. Push to `main`. Deploys automatically.

### Add a devlog project

1. Copy `html/devlog/healbot/index.html` to `html/devlog/<project>/index.html`
   and change the header and posts. Put `class="proj-<name>"` on `<main>` and the
   header.
2. Add a `.proj-<name>` colour and a `::before` texture to `html/site.css`
   (copy `.proj-heal` or `.proj-gym`).
3. Add a card to `html/devlog/index.html` (copy an existing `a.banner.card`).

### Add a new page/subpath

1. Create a directory under `html/` (e.g. `html/newpage/index.html`)
2. Push to `main` — nginx serves it at `sevis.fi/newpage/` via `try_files`

### Edit styles

Shared styles: `html/terminal.css` is the vendored terminal theme (do not restyle it), `html/site.css` holds this site's own styling. The game page is self-contained (inline CSS, no external requests). Keep the site free of third-party requests.

The nav is responsive:
- Desktop: fixed top-right
- Mobile (≤600px): relative, centered, wraps

### Add images

Drop them in the relevant directory (e.g. `html/devlog/`) and reference with an absolute path (`/devlog/image.png`).

## Pipeline

### What happens on push to `main`

1. **Prepare** — SSH into the VPS, remove `html.new` and `html.old` (never the live folder)
2. **Upload** — SCP `html/*` to `/var/www/sevis.fi/html.new/`
3. **Swap** — check `html.new` has `index.html` and `site.css`, then `html` becomes `html.old` and
   `html.new` becomes `html`. If the upload failed or is incomplete, nothing is swapped and the live
   site stays as it was. Then `nginx -t && systemctl reload nginx`.

The previous version stays in `html.old` until the next deploy. Roll back on the VPS with
`cd /var/www/sevis.fi && mv html html.bad && mv html.old html`.

### Secrets (GitHub repo settings)

| Secret | Purpose |
|--------|---------|
| `VPS_HOST` | Hetzner VPS IP |
| `VPS_USER` | SSH user |
| `VPS_SSH_KEY` | Private key for SSH |

### Important notes

- Deleted files disappear from the server on the next deploy (the whole folder is replaced)
- No build step — files are served as-is
- CSS may be cached by browsers after updates — hard refresh (Ctrl+Shift+R) to see changes
- TLS is managed by Certbot on the VPS (auto-renews)

## Server

- **Provider**: Hetzner VPS
- **Web server**: nginx
- **TLS**: Let's Encrypt via Certbot
- **OS**: (check VPS)
- **Site root**: `/var/www/sevis.fi/html/`
- **nginx config**: `/etc/nginx/conf.d/sevis.fi.conf` (copy in `nginx/`; the pipeline reloads nginx but does **not** copy this file, so edit on the VPS, then update the repo copy)
- **Beta app**: `sevis.fi/beta/` is served from `/var/www/beta-site/` (outside `html/`), deployed by the `liftsquatch` repo on `v*` tags. The wipe step below does not touch it.

## More infrastructure docs

VPS, NAS, secrets, runbooks and history are in the private `vps-setup` repo (`INFRA.md`).

## Adding a subdomain

1. Add DNS A record pointing to VPS IP
2. Add new nginx server block in `nginx/`
3. Run `certbot --nginx -d newdomain.sevis.fi` on the VPS
4. Update deploy workflow if needed
