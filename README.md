# Dr. Rogério Blitz — portfolio

Static, English-language profile for GitHub Pages. Plain HTML, one stylesheet,
locally hosted fonts, no build, JavaScript, cookies, analytics or third-party
requests on page load. Dark mode follows the operating system preference.

## Preview

From this directory:

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Open http://127.0.0.1:4173/. Serve over HTTP rather than opening a file: navigation
and asset paths are rooted at `/`.

## Edit

- `index.html`: identity, services, evidence and contact.
- `imprint/index.html` and `privacy/index.html`: legal pages.
- `404.html`: error page.
- `assets/css/site.css`: local font declarations, design tokens and responsive rules.
- Shared navigation and footer are repeated in all four HTML files; update each copy.
- Mobile table labels are explicit `data-label` attributes; keep them consistent
  with the column headings. The table uses CSS only and remains a real table.
- Fonts: Latin WOFF2 from `@fontsource/instrument-sans@5.2.8` and
  `@fontsource/jetbrains-mono@5.2.8`. OFL licences are in `assets/fonts/`.

## Required owner details before publishing

Do not publish the current placeholder values. Replace:

- Personal GitHub profile URL: currently omitted until supplied and verified.
- Public CAIRN and Terminology Search-Metadata API repository URLs: currently
  shown as releases in preparation, without broken placeholder links.
- ORCID is verified and set to `https://orcid.org/0000-0002-4505-4593`.
- Domain `rogerioblitz.com` is set in canonical/Open Graph URLs, `robots.txt`,
  `sitemap.xml` and `CNAME`. The imprint email uses the same domain.
- Still open: highlighted postal address and VAT details in the imprint.
  Remove the VAT section when not applicable.

Keep the legal copy subject to owner review before go-live. GitHub and ORCID
links have no yellow background; yellow placeholders are reserved for missing
legal details. Add the personal GitHub profile to navigation, footer and Person
structured data once verified.

## Deploy to GitHub Pages

This repository is intended for a user site (`<user>.github.io`) or a custom domain
served at `/`. A project site under `/<repository>/` requires changing root-relative
links and asset paths throughout the HTML files before deployment.

1. Fill the owner details above and review the legal pages.
2. Run the workspace's pre-publication check from the workspace root:
   `tools/prepublish-check.sh repos/portfolio`. Install gitleaks first. The current
   placeholder email and upstream font-author licence addresses are expected
   email scan findings; review these deliberately, without removing licence notices.
3. Create the selected GitHub repository, commit and push `main`.
4. In Settings → Pages choose **Deploy from a branch**, **main**, **/ (root)**.
   `.nojekyll` is included. There is no dependency installation or build step.
5. For a custom domain, add `CNAME`, configure DNS and enable **Enforce HTTPS**.
6. Recheck the deployed origin and link the website from LinkedIn.

## Verification

See `VALIDATION.md` for local checks and remaining release checks.
