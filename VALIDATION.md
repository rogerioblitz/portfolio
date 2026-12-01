# Local verification — 2026-11-28

Verified with local Google Chrome (headless) and a Python HTTP server.

- All four HTML pages checked at 360, 820 and 1440 CSS pixels in both light
  and dark mode (24 combinations).
- No document overflow; mobile table rows use the stacked grid layout and
  explicit column labels; service cards stack at the requested breakpoint.
- Screenshots reviewed for mobile light mode and desktop dark mode.
- Local fonts load successfully. All page-load requests stay on the local
  origin; no cookies, console errors or page errors were observed.
- All local navigation targets, assets and fragment identifiers exist.
- Each page has one h1; table headers carry `scope="col"`; legal footer links
  mark the current page with `aria-current="page"`.
- HTML Validate 11.23.0 recommended checks: zero errors. The editorial
  `long-title` rule was disabled to retain the exact title required by the brief.
  This is a local HTML validation, not a W3C Nu HTML Checker result.
- Lighthouse (mobile, home page): Performance **100**, Accessibility **100**,
  Best Practices **100**, SEO **100**. Local measurements are not a guarantee
  of the eventual deployed scores.
- External HTTP checks: Zenodo DOI returns 200; JMIR DOI returns 202.
  LinkedIn returns 999 to automated requests, so its destination requires a
  manual check. GitHub and ORCID placeholder destinations were not tested.

## Remaining release checks

- Supply owner details and replace legal placeholders and reserved
  `DOMAIN.invalid` metadata. ORCID is now verified; personal GitHub and the two
  unreleased software URLs still need owner confirmation. No broken placeholder
  links are presented to visitors.
- Have the owner review the legal texts before deployment.
- Check final personal GitHub, CAIRN and Metadata API URLs once supplied.
- Run the W3C Nu HTML Checker and the workspace pre-publication check.
- Repeat network, cookie, HTTPS, link and Lighthouse checks on GitHub Pages.

## Copy and colour revision

- Positioning and services now cover semantic interoperability / ontologies,
  end-to-end AI solutions and AI-ready data platforms.
- Project descriptions distinguish MMO authorship, HiTOP release authorship,
  historical CHRONOS deployments and Metadata API predecessor usage.
- Remote availability welcomes international enquiries; EU-only wording removed.
- Red accents replace blue in both themes, including keyboard focus and favicon.
- Hover checked in Chrome: contact button uses #a32936 (light) and #ff98a2 (dark).
- ORCID verified against its official public record and HiTOP CITATION.cff.
- Social links have no yellow background; no GITHUB_USER / ORCID_ID href remains.
- The revised home page again scores 100 in all four requested Lighthouse categories.
- HTML Validate passes across all four pages after the revision.

External links after revision: ORCID, both ontology repositories, Zenodo and
CHRONOS DOIs, both GitHub documentation links and LinkedIn privacy policy return
HTTP 200. JMIR DOI returns 202; LinkedIn profile returns 999 to automated HTTP
requests, but the indexed public profile confirms the identity and destination.

## Content extension — 2026-12-01

- Home page extended with: ways to work together, working principles and a broader standards strip.
- Experience and publications sections were added, then removed again as redundant with LinkedIn and ORCID (owner decision, 2026-12-01).
- (superseded) Extended with:
  experience (2011–today, current employers described neutrally),
  selected peer-reviewed publications and a broader standards strip.
- Publication list taken from the public ORCID record
  (pub.orcid.org/v3.0/0000-0002-4505-4593/works); all nine DOIs resolve (HTTP 200).
  ORCID confirms the MMO article is in JMIR Mental Health (2026).
- Rendered in headless Chrome at 1440 px (light/dark) and 500 px; no overflow.
- Pre-publication check: only remaining finding is the imprint email placeholder.
