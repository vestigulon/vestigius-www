# vestigius-www

The vestigius.app one-pager. Single-file static site.

## Deploy

Cloudflare Pages — connect this repo, build command empty, build output `/`, custom domain `vestigius.app`. Cert auto-provisioned (DNS on Cloudflare).

Bulk redirects in Cloudflare for the defensive holds:

| From | To | Code |
|---|---|---|
| `vestigius.org` | `https://vestigius.app/` | 301 |
| `vestigulon.com` | `https://vestigius.app/` | 301 |
| `vestigulon.org` | `https://vestigius.app/` | 301 |
| `vestigulon.app` | (reserved for future developer portal) | — |

## Brand stack

- **Vestigius** — primary marketing surface; trademark target; product homepages live here
- **Vestigulon** — secondary code/dev surface; org name on GitHub at `github.com/vestigulon`

Same pattern as Tailscale (`tailscale.com` + `tailscale-dev`) / HashiCorp / Cloudflare.
