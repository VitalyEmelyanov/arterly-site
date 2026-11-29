# arterly.app

Static pages for the Arterly iOS app, served by GitHub Pages at https://arterly.app. No build step: plain HTML and one stylesheet.

| Route | Purpose |
|---|---|
| `/` | Landing page (App Store Connect "Marketing URL") |
| `/privacy/` | Privacy policy (App Store Connect "Privacy Policy URL", in-app Privacy Policy link) |
| `/support/` | Support page (App Store Connect "Support URL") |
| `/404.html` | Not-found page |

Terms of Use link to Apple's standard EULA.

## Publish
1. Create an empty public repository on GitHub, for example `arterly-site`, and push this folder to `main`.
2. Repository → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Custom domain: `arterly.app` (already in `CNAME`). Turn on "Enforce HTTPS" once the certificate is issued.

## DNS at your registrar
| Type | Name | Value |
|---|---|---|
| A | `@` | 185.199.108.153 |
| A | `@` | 185.199.109.153 |
| A | `@` | 185.199.110.153 |
| A | `@` | 185.199.111.153 |
| AAAA | `@` | 2606:50c0:8000::153 |
| AAAA | `@` | 2606:50c0:8001::153 |
| AAAA | `@` | 2606:50c0:8002::153 |
| AAAA | `@` | 2606:50c0:8003::153 |
| CNAME | `www` | `<github-username>.github.io` |

Recommended: verify the domain in GitHub (profile Settings → Pages → Add a domain) so no one else can claim it for their Pages site.

## Keep in sync with the app
- Update the privacy policy, with a new effective date, before shipping anything that changes data handling (for example usage statistics or "Delete all data").
- The landing text and the "Important" note follow `store/metadata/en-US/description.txt` and `docs/APP_STORE_COMPLIANCE.md` §3 in the app repo.
