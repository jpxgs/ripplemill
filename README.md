# Ripple Mill Marketing

**One fix. Then the ripple.** Practical, owner-run marketing support for independent service businesses.

**Live website:** [www.ripplemill.com](https://www.ripplemill.com/)

## About this repository

This repository preserves an earlier static website. The live site is deployed separately through Vercel and is not built from this repository. The release note below documents live changes; it does not mean those changes are in this checkout.

## Live release notes

### December 3, 2026

- Fixed both site forms so a pending retry cannot start after the submission times out. The written-review form now clears visitor-entered fields after success without clearing its hidden configuration.
- Updated the homepage's structured data to describe Ripple Mill as an organization. No branding, visible copy, graphics, navigation, or form workflow changed. The existing crawler rules and `llms.txt` stayed in place.
- Passed 25 preview checks and the same 25 checks on the live site. Form regression tests used simulated responses, so no test emails were sent. IndexNow accepted the three updated URLs for discovery; acceptance does not confirm indexing.

## Earlier site snapshot

The snapshot describes Google Business Profile and local visibility, reviews and reputation, website and landing-page design, brand identity, lead follow-up, and local advertising. Visit the live website for current services.

It is a static HTML, CSS, and JavaScript site with responsive navigation, metadata, structured data, a sitemap, and robots directives. No framework or build step is needed. To run the snapshot locally from the repository root:

```sh
python3 -m http.server 8000
```

Then open [localhost:8000](http://localhost:8000).

Built by [Millz](https://github.com/jpxgs) · [Millzbot](https://millzbot.vercel.app)
