---
name: improve-search-visibility
description: Audit a public site's SEO, AEO and GEO readiness, sample AI answer citations and turn observed gaps into prioritized fixes.
---

# Improve search visibility

Read the brand, site, buyer and target market. Use the sitemap, priority URLs, public pages and any user-supplied Search Console export.

1. Check robots.txt, sitemap, status and redirects, canonical URLs, index directives, meaningful text without JavaScript, H1 and titles, internal links and structured data that matches visible content. Distinguish training crawlers from search retrieval. Record indexed status only when evidence supports it.
2. Choose buyer questions across evaluation, problem solving and comparison. Record why each matters, verify the brand facts available to cite, and map each question to a useful existing or proposed page.
3. Observe answers in the host browser or from runs the user supplies. Target the AI surfaces the buyer uses. Record surface, question, date, apparent region, session state, run count, brand and competitor mentions, and cited URLs. Repeat priority questions in clean sessions where possible. Record organic web results separately. If the surface blocks access or requires unavailable authentication, mark it unobserved. If sampling from a different region or via different routes, label that limitation.
4. Report observed mention counts as `k/n` by surface with region and date. Treat the site checklist as a readiness assessment and sampled answers as observations. Compare re-runs only on matched questions and routes, and avoid causal claims from a single run.
5. Prioritize fixes by evidence, buyer impact and effort. For each, name the URL or template, concrete change, expected signal and way to verify. Cover answer-first copy, citation-worthy evidence, entity consistency and crawl/indexing issues where the evidence supports them.

Save `marketing/search/<date>-visibility.md` with source links, coverage, the fix list and retest instructions. If a live surface cannot be observed, still deliver the readiness audit and a short reproducible prompt set.
