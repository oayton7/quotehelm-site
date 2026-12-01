# 2026-12-01 · Questions page for answer engines

- **Date:** 2026-12-01
- **Author:** Claude Code
- **Pull request:** [oayton7/quotehelm-site#19](https://github.com/oayton7/quotehelm-site/pull/19)
- **What changed:** Added `/questions/`, which gathers every question already answered on the site (66, deduplicated) with its short answer and a link to the source page, grouped by topic, trade and area. It uses CollectionPage and breadcrumb structured data but no FAQ markup, so the same questions are not marked up twice. Linked from every footer, the guides index, the sitemap and `llms.txt`. The to-do list adds requesting indexing in Search Console and Bing.
- **Why:** Oscar asked for answer engine optimisation (AEO) and approved a single page that answer engines can read for every common question.
- **Decisions affected:** None. Answers are copied from existing pages; no new claims. Price answers use "from £225".
- **Open items / next steps:** Oscar to request indexing for the new pages in Search Console and Bing. Add new questions to their source page first, then to this page.
