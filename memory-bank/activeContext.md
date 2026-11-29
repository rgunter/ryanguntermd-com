# Active Context — RyanGunterMD.com (`c:\code\ryanguntermd-com` — November 28, 2026)

## 1. Current Focus
We activated live HTTPS SSL security on **`https://ryanguntermd.com`** (`CN=ryanguntermd.com`, valid through `2027-02-25`) by setting `CNAME` to `ryanguntermd.com` (the primary apex domain where GitHub's Let's Encrypt certificate is already issued), adding an instant `<head>` HTTP-to-HTTPS upgrade redirect in `c:\code\ryanguntermd-com\index.html`, and re-queuing GitHub Pages' background certificate job (`"state": "new"`, `"domains": ["ryanguntermd.com", "www.ryanguntermd.com"]`) so `www.ryanguntermd.com` is also added to the SAN certificate automatically.

## 2. Just Completed
- **Fixed "Not Secure" & Activated Live HTTPS on `https://ryanguntermd.com` (`c:\code\ryanguntermd-com\CNAME`, `c:\code\ryanguntermd-com\index.html`):** Inspected the live TLS certificate on GitHub's Fastly CDN (`CN=ryanguntermd.com`), switched `CNAME` to `ryanguntermd.com` so the site serves over its valid Let's Encrypt certificate immediately, added an instant `<head>` redirect upgrading `http://ryanguntermd.com` and `http://www.ryanguntermd.com` to `https://ryanguntermd.com`, and reset GitHub Pages' certificate queue so `www.ryanguntermd.com` is added to the certificate SANs in the background.
- **Live Cutover & Ownership Consolidation (`gunter.ryan@gmail.com`):** Embedded Pearland & Sugar Land Google Maps iframes, pointed Gunter Egg links to `https://www.gunterindustriesllc.com`, and consolidated Owner/Admin access across Squarespace, GA4 (`G-04P3JH42YD`), and Search Console.

## 3. Active Issues / Blockers
- None (`https://ryanguntermd.com` serves `HTTP/1.1 200 OK` with valid SSL right now; once GitHub's background SAN update finishes for `www.ryanguntermd.com`, the GitHub API `https_enforced` flag can also be toggled to `true`).

## 4. Immediate Next Steps
1. **Future ReferralNet™ Insurance Widget Integration (`c:\code\Insurance Plan Database\` ➔ `c:\code\ryanguntermd-com\index.html`).**


