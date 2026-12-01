# Pillion Web business and website

Pillion Web is Oscar Ayton’s business for practical websites and enquiry systems for trades firms. It replaces the earlier working name Tandem, which conflicts with Tandem Bank. The live site still trades as Quotehelm at getquotehelm.co.uk until the move to pillionweb.co.uk is complete. This repository contains the live site, a website concept, the business plan and delivery guidance, and a preserved copy of the original Quotehelm site.

**Oscar: start with [START HERE](docs/00-start-here.md).** The first milestone is one paid, tightly scoped enquiry-capture installation that works reliably and has documented costs.

## Current status

Last updated 1 December 2026. Every pull request updates this section and adds a row to Progress below, so anyone or any AI agent reading this page sees the latest state.

- **Brand:** Pillion Web chosen (decision D01) and live. Companies House and UK IPO trademark checks are still to do.
- **Domain and email:** pillionweb.co.uk bought on GoDaddy (D08), with its A records and www CNAME pointing at GitHub Pages. getquotehelm.co.uk is registered on Porkbun and paid through 21 October 2027; it will forward to pillionweb.co.uk after the rebrand merges. Zoho Mail is set up on it, with MX, SPF, DKIM and DMARC records in place and mail reaching Zoho. oscar@pillionweb.co.uk is set up as an alias on Oscar’s mailbox and a test email arrived on 30 October. The main mailbox address stays oscarayton@getquotehelm.co.uk for now, because Emelia and logins use it. Cold email stays on getquotehelm.co.uk while the new domain builds sending reputation.
- **Live site:** pillionweb.co.uk, trading as Pillion Web (previously Quotehelm), offering three services: enquiries to your phone (£345), right details on Google (£225) and a new website (£1,095), with optional £59 a month maintenance (D03). Contact: oscar@pillionweb.co.uk.
- **Rebrand:** live since 30 October 2026 ([oayton7/quotehelm-site#9](https://github.com/oayton7/quotehelm-site/pull/9)). getquotehelm.co.uk forwards to pillionweb.co.uk at Porkbun (permanent 301, keeping paths, wildcard on), with a free Porkbun certificate for https links. Redirect confirmed working by Oscar on 31 October. HTTPS is enforced in GitHub Pages, pillionweb.co.uk is verified in Google Search Console (domain property) and the sitemap is submitted. Still to do: Change of address from the getquotehelm.co.uk property, if it was verified.
- **Pilot terms:** approved (D04, D05, D07): £345 setup, 50% upfront and 50% before go-live, optional £59 a month maintenance with the first month free.
- **Test build:** Stage 1 works with synthetic enquiries. SMS (Stage 2) and most acceptance tests are still to do.
- **Search and AI visibility:** seven guides at /guides/, seven trade pages (scaffolders added) and six town pages (Chichester, Bognor Regis, Worthing, Brighton, Portsmouth, Southampton), each with question headings, answer-first copy and matching structured data. Tracking sheet in [docs/15](docs/15-seo-geo-tracking.md). The site is in Google Search Console and Bing Webmaster Tools with the sitemap submitted, and the LinkedIn company page ([linkedin.com/company/146921031](https://www.linkedin.com/company/146921031/)) is linked from the structured data. The Business Profile draft, standard wording, listings and LinkedIn checklist are in [docs/16](docs/16-local-search-pack.md). Oscar meets clients in person when needed, so Pillion Web is eligible for a Business Profile. Still to do: create and verify it, directory listings and the first GEO check.
- **Google Business Profile:** verified in November 2026 (https://g.page/r/CY5VX_toBv5LEBM) as a service business (West Sussex, East Sussex, Hampshire; category Website designer), and linked from the site’s structured data. Next: complete the profile and collect real reviews.
- **SEO and GEO tune-up (27 November):** About page, question sections on all seven trade pages, placeholder notice removed from the form markup, `knowsAbout` in the structured data, and a first search baseline in [docs/15](docs/15-seo-geo-tracking.md). A Questions page (`/questions/`) followed on 1 December.
- **Google Ads:** a Smart campaign draft exists but is not published and has no payment details. Parked: ads are paid and do not help normal search or AI answers. Conditions before any launch are in [docs/17](docs/17-oscar-to-do.md).
- **Yell:** free listing created and waiting for Yell’s approval. The street address must be hidden before it goes public (see the [to-do list](docs/17-oscar-to-do.md)).
- **Phone and LinkedIn:** Oscar’s mobile, 07825 254268, is published on the site, Google and Yell so every listing matches. The LinkedIn company page has the tagline, services and About filled in.
- **Next:** Oscar’s [to-do list](docs/17-oscar-to-do.md): finish Yell, then FreeIndex; the Business Profile video back in Chichester; then Bing Places and Apple Business Connect; then the first GEO check.

The full history is in the [progress log](docs/log/README.md) and decisions are in the [decision register](docs/10-decisions.md).

## Progress

| Date | Milestone |
| --- | --- |
| 1 December 2026 | Home page simplified from eight sections to five. |
| 1 December 2026 | Questions page added: every answer on the site in one place, for search and AI answer tools. |
| 27 November 2026 | Google Business Profile verified and linked from the site’s structured data. |
| 27 November 2026 | SEO and GEO tune-up: About page, questions on every trade page, crawlable form markup fixed, first search baseline recorded. |
| 10 November 2026 | Phone number added to the site footer, contact page, structured data and `llms.txt`; LinkedIn company page completed. |
| 10 November 2026 | Yell listing created, awaiting approval; address and phone number to resolve first. Tagline chosen (“Quote forms, websites and Google listings that help trades firms win more work”) and added to the structured data and `llms.txt`. |
| 10 November 2026 | Google Business Profile created (verification pending); Google Ads draft parked; Oscar’s [to-do list](docs/17-oscar-to-do.md) and a refreshed Grok brief added. |
| 10 November 2026 | Scaffolders page, five new town pages and four question guides added, with FAQ structured data; local search pack (Business Profile draft, listings, LinkedIn checklist) in [docs/16](docs/16-local-search-pack.md). |
| 31 October 2026 | Site added to Bing Webmaster Tools and a LinkedIn company page created, linked from the site’s structured data. |
| 31 October 2026 | HTTPS enforced; pillionweb.co.uk verified in Google Search Console and sitemap submitted. |
| 31 October 2026 | Guides section added (missed enquiries, Google details, website costs), better page titles, and SEO and GEO tracking set up. |
| 31 October 2026 | getquotehelm.co.uk set to forward to pillionweb.co.uk at Porkbun, with a certificate for https links. |
| 30 October 2026 | Site rebranded to Pillion Web and moved to pillionweb.co.uk ([#9](https://github.com/oayton7/quotehelm-site/pull/9)). |
| 30 October 2026 | Zoho Mail set up on pillionweb.co.uk and oscar@pillionweb.co.uk working (test email received). The rebrand to Pillion Web, with the new contact email, is prepared in draft pull request [#9](https://github.com/oayton7/quotehelm-site/pull/9). |
| 30 October 2026 | Pillion Web chosen as the brand, replacing Tandem, and pillionweb.co.uk bought. See the [decision register](docs/10-decisions.md). |
| 29 October 2026 | Pilot terms approved (£345 setup, 50% upfront and 50% before go-live, optional £59 a month maintenance) and the live Quotehelm site narrowed to three offers: enquiries to your phone, right details on Google and a new website. See the [decision register](docs/10-decisions.md). |
| 29 October 2026 | Stage 1 test flow working with synthetic enquiries: Tally form → Make → duplicate check → Airtable record → email to Oscar → marked Sent, with failed emails marked Failed. SMS and the wider test suite are next. See the [first test build results](docs/14-first-test-results.md). |

## What is where

| Location | Purpose |
| --- | --- |
| [`site/`](site/) | Tandem website concept: static HTML, CSS and an illustrative workflow demo |
| [`docs/`](docs/) | Business plan, operating playbooks, learning path and next steps |
| [`docs/log/`](docs/log/) | Progress log: one entry per merged pull request, plus a current-state summary |
| [`docs/templates/`](docs/templates/) | Reusable discovery, scope, pilot-result, decision and log entry templates |
| [`archive/`](archive/) | Preservation notes and an exact dated snapshot of Quotehelm |
| Existing root HTML, assets and domain files | Current Quotehelm site, retained during refinement |
| [`scripts/check_starter.py`](scripts/check_starter.py) | Dependency-free checks for links, brand, JavaScript syntax and archive integrity |

This uses ordinary folders in one repository. No nested Git repository or submodule is needed. The archive remains reference material; new changes belong in `site/` and `docs/`.

## Read the plan

1. [Start here and first seven days](docs/00-start-here.md)
2. [Business plan and financial assumptions](docs/01-business-plan.md)
3. [First offer and pricing](docs/02-offer-and-pricing.md)
4. [Build the test system and prove delivery](docs/03-delivery-and-test-plan.md)
5. [Customer discovery and first sales](docs/04-sales-playbook.md)
6. [SEO, GEO and the Grokbot brief](docs/05-search-and-content.md)
7. [Operations, privacy and launch readiness](docs/06-operations.md)
8. [Learning through delivery](docs/07-learning-path.md)
9. [90-day roadmap and decision gates](docs/08-roadmap.md)
10. [Competitors and sources](docs/09-competition-and-sources.md)
11. [Brand and unresolved decisions](docs/10-decisions.md)
12. [Using this repository and launching safely](docs/11-repository-guide.md)
13. [Progress log and current state](docs/log/README.md)
14. [Build the test enquiry flow](docs/12-test-build-guide.md)
15. [First pilot pack: offer, messages and first conversation](docs/13-first-pilot-pack.md)
16. [First test build results](docs/14-first-test-results.md)
17. [SEO and GEO tracking](docs/15-seo-geo-tracking.md)
18. [Local search pack: Business Profile, listings and LinkedIn](docs/16-local-search-pack.md)
19. [Oscar’s to-do list](docs/17-oscar-to-do.md)

## Preview the Tandem site

From the repository root, run:

```sh
python3 -m http.server 8000 --directory site
```

Open `http://localhost:8000`. The website is intentionally marked `noindex,nofollow`. Its enquiry demonstration sends nothing. The contact action prepares an email draft addressed to Oscar’s existing Quotehelm email; a Tandem domain/email has not been selected or verified.

The scope and separate running-cost wording are **proposals**, not approved customer promises. The £345 setup figure comes from the current Quotehelm offer. Do not remove the concept notices until those decisions are settled.

## Validate

```sh
python3 scripts/check_starter.py
```

Python 3 is required. Node.js, when installed, is used to check inline JavaScript syntax. Browser QA remains necessary for layout and interaction changes. This is a static starter, not a production backend or an automation implementation.

## Contribution and deployment

Create a branch, change a bounded part, check it, and open a pull request. Keep production deployment as a separate decision. Do not copy `site/` over the root without the migration checklist in the repository guide.

The root site is documented as deploying from `main`. This starter does not change that configuration. A future deployment should publish only the intended website directory, not this entire repository or its archive. The current GitHub Pages hosting arrangement also needs review against GitHub’s commercial-use restrictions.

This is a public repository. Never commit credentials, real customer submissions, lead lists, private financial records or employer information. Templates contain no real customer data.

Prepared 28 October 2026. Public competitor offers and assumptions are dated in the source register. Recommendations are hypotheses to test, not revenue forecasts or guarantees. No new licence is granted over the existing materials.
