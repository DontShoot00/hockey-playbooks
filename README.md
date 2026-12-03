# Hockey Playbooks

Free hockey playbooks for new players, live at **https://hockeytimeplaybook.com**.

| Page | Address | What it is |
|---|---|---|
| Home | `/` | Pick a playbook |
| Girls | `/girls` | Girls' ice hockey: positions, 70 drills, rules |
| Boys | `/boys` | Boys' ice hockey: positions, 71 drills, rules (incl. body checking) |
| Roller | `/roller` | Roller hockey for everyone: 4-on-4 positions, 76 drills, rules |

## How this repository is set up

- `public/` holds the whole website. Each app is a folder with its own `index.html`.
- `wrangler.jsonc` tells Cloudflare to serve `public/` and connects
  `hockeytimeplaybook.com` and `www.hockeytimeplaybook.com`.

Changes pushed to `main` are deployed by Cloudflare Workers Builds.
