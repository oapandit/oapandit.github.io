# Homepage improvement plan: oapandit.github.io

Written for: Onkar, as the working plan for the personal site.
Source reviewed: local repo at `/Users/onkar.pandit/PycharmProjects/oapandit.github.io`, branch `redesign`, HEAD `9c8dadd`. Working tree clean except untracked `.idea/`.
Files reviewed: `index.html` (292 lines), `assets/css/site.css` (154 lines), `assets/js/site.js` (24 lines).

Not yet verified: the live site at https://oapandit.github.io/ was not fetched, so this plan describes the local redesign branch. Content claims (metrics, dates, "state-of-the-art" statements) were not checked against the papers.

---

## 1. Current state in brief

- Single static page, no build step. Five hash-routed tabs (About, Work, Publications, Writing, CV) driven by `site.js`. Without JS, every section is shown in order.
- Clean, sober visual system: one accent colour (`#3D4F63`), Instrument Sans, 1040px container, a sticky side panel on About.
- Content is strong. The Work and Publications sections carry real metrics, which is the page's best feature.
- Main weaknesses: the CV tab is a placeholder even though the PDFs exist in `files/`, there is a routing bug on placeholder links, content is repeated across tabs, there is no dark mode or print styling, and SEO and accessibility basics are thin.

---

## 2. Site-wide (affects every tab)

### Bugs and correctness
1. **Placeholder CV links route to About.** The CV links use `href="#cv-short"` and `href="#cv-long"`. `site.js` does not recognise those hashes, so `show()` falls back to `about`. Clicking "Short CV (PDF)" jumps to About. `aria-disabled` does not stop navigation. Fix together with the CV tab (section 7).
2. **`site.js` scrolls to top on every hashchange**, including the initial load. That is fine for tabs, but it also breaks any in-page anchor. Keep the behaviour and use a `data-tab` check so only real tab changes scroll.
3. **Unused CSS.** `.group`, `.group-title`, `.note` have no matching markup. `.item` styling is used only by Writing. Remove dead rules so the stylesheet matches the markup.
4. **Heading order.** The page `<h1>` is in the side panel, which comes after the About `<h2>` in DOM order. Put the name in an `<h1>` that comes first, or make the tab headings `<h1>` and the name a visually styled element.
5. **Inconsistent status vocabulary.** Work tags mix "Released", "In progress", "Ongoing", and years ("2026", "2025", "2024"). Pick one scheme: for example `Released`, `In progress`, `Ongoing`, or `Archived`, and put dates only in the meta line.
6. **Stale or unclear dates.** Today is 22 Dec 2026, but "Jais 3 (October 2026)" reads as a future or unconfirmed release. Confirm the status or relabel it.
7. **Misleading link text.** "Jais 3 (October 2026)" points to the Hugging Face org page, not a model. Either link a specific model or say "Hugging Face organisation".

### Content and structure
8. **Repeated content.** Jais and Nanda appear in About highlights, Work, and Publications. Keep About as a short summary and link to the Work entries with anchors, so each fact lives in one place.
9. **Mixed voice.** Work mixes first person ("My work covered...") with impersonal phrasing ("Implemented and ran..."). Choose one, probably first person past tense, and apply it across all entries.
10. **Long bullet lists.** Several Work entries have 5 to 7 dense bullets. Split into "Problem / What I built / Result" per entry, or cut to the 3 strongest bullets.
11. **Unclear claims.** Phrases like "state-of-the-art" and "halving Hindi tokenization cost" need a citation or a source link. Check each against the paper before the next publish.
12. **Consistent units and numbers.** Mix of "343 billion words" and "65-billion-token", "5,000 samples" and "450K-sample". Use one style (for example "65B tokens", "450K samples").
13. **Unused assets.** `images/onkar_dp_mahabaleshwar.jpg` (788 KB) is not referenced. Remove it from the repo or use it. `images/onkar_dp.jpg` is 142 KB, which is fine.
14. **Unrelated PDFs in `files/`.** `calculus.pdf`, `probability.pdf`, `stats.pdf`, `linear_algebra.pdf`, `vector_analysis.pdf`, `deep_learning.pdf`, `machine_learning.pdf` (about 4.5 MB together) are not linked from the page. Move them out of the site repo or link them from a Teaching or Notes section if they are meant to be public.
15. **`.idea/` is untracked.** Add `.idea/` and `.DS_Store` to a `.gitignore`.

### Performance and external resources
16. **Third-party CSS has no SRI hashes.** Font Awesome and Academicons load from cdnjs without `integrity`. Add `integrity` and `crossorigin` attributes, or self-host the two icon sets to drop two external requests.
17. **Google Fonts and Google Tag Manager load on every page view.** Keep the analytics if wanted, but consider `font-display` tuning and a short privacy note. The site serves visitors in the UAE and EU, so a cookie or consent notice may be needed.
18. **Photo size.** `onkar_dp.jpg` is 1391 x 1313 px at 142 KB. Add `srcset` or a 600 px variant for the side panel.

### SEO and sharing
19. **Add JSON-LD `Person` schema** with name, job title, employer, `sameAs` links (GitHub, LinkedIn, Scholar, Medium), and `alumniOf` (Lille, INRIA, IIT Kanpur). This helps search results show the right entity.
20. **Add `robots.txt` and `sitemap.xml`.** Single-page site, so this is small work.
21. **Add `apple-touch-icon` and a 1200 x 630 `og:image`.** Currently `og:image` reuses the portrait, which crops poorly on social cards.
22. **Use the Twitter/X link carefully.** `twitter.com` redirects now; `x.com` is the current domain. Also consider removing the link if it is not used.
23. **Obfuscate or replace the `mailto:` link** to reduce spam harvesting. A contact form (for example via Formspree) or a plain email in text is an option.

### Accessibility and behaviour
24. **Keyboard navigation for tabs.** The nav is a list of links, which is correct. If tabs are kept, add arrow-key support and `role="tablist"`/`tab`/`tabpanel` only if the markup changes to match.
25. **Focus management on tab change.** After switching tabs, move focus to the new section's `<h2>` so screen-reader users know the content changed.
26. **Contrast check.** `--muted: #6B6B6B` on white is about 5.3:1, which passes AA for body text. The chip text on `#F3F4F5` should be checked with a contrast tool.
27. **Reduced motion.** There is no animation today. Keep it that way, or wrap any future transition in `prefers-reduced-motion`.

### Visual and layout
28. **Dark mode.** Add `prefers-color-scheme: dark` tokens in `:root`. The colour system already uses variables, so this is mostly values.
29. **Print stylesheet.** A `@media print` block that hides the nav and side panel and expands the CV/Publications would make the page usable as a printed reference.
30. **Mobile check.** The 860px breakpoint moves the side panel below the text. Test at 375px for the tab bar: it scrolls horizontally, which is acceptable but should be checked on iOS Safari.
31. **Avatar transform hack.** `.avatar` uses `transform: scale(1.25)` to crop. Re-crop the source image instead and remove the transform.

### Process
32. **Add a short README** covering how to edit content, how to preview locally (`python -m http.server`), and where the PDFs go.
33. **Add an HTML validation and link-check step** before each publish (W3C validator, and a broken-link check for the external URLs).

---

## 3. About tab

**Current:** lede, "Now" bullets, "Highlights", "Background" paragraph, focus-area chips, and a side panel with photo, name, role, and icon links.

1. **Make the lede sharper.** It is a good one-sentence summary. Consider one line about what you are looking for or open to, if relevant.
2. **"Now" is useful but goes stale fast.** Add a "Last updated: Dec 2026" line so visitors know it is current.
3. **Highlights duplicate Publications.** Keep the top three papers here and link to the Publications tab for the full list.
4. **Background paragraph is long.** Split into a short paragraph plus a timeline list (2017–2021 Lille/INRIA, 2021–2023 ISI Kolkata, 2023–present Inception). A timeline reads faster and handles the gaps.
5. **Focus chips are not links.** Make them link to the relevant Work or Publications entries, or remove the `<ul>` semantics if they are decorative.
6. **Side panel icons have no visible labels.** They have `aria-label`, which is good. Consider a text fallback on hover or a "Find me" caption for clarity.
7. **Email is a plain `mailto:`.** See section 2, item 23.
8. **Photo choice.** The side panel crops the portrait with a transform. Re-crop and use a 1:1 image at 600 px.

---

## 4. Work tab

**Current:** 11 project articles (Jais, Nanda, Domain LLM, Agentic RL, Math reasoning, Vulnerability detection, Eval platform, Infrastructure, Weather downscaling). Each has a status tag, title, date range, summary, and bullets.

1. **Order by relevance and recency, not by category.** The most visible items are the 2026 work (vulnerability detection, Jais 2, Nanda). Consider a "Selected" group of 4 and an "Earlier" group for the rest.
2. **Group related entries.** Math reasoning and Agentic RL are both post-training. Domain LLM, Eval platform and Infrastructure are the platform side. A short group label per cluster would help scanning.
3. **Standardise the entry format.** Each entry: status, title, date, one-line summary, 3 bullets max, optional links. Move extra detail to a linked write-up.
4. **Fix status tags.** See section 2, item 5. Suggested tags: `Released`, `In progress`, `Ongoing`, `Archived`.
5. **Add outcomes and links to every entry.** Entries with links (Jais, Nanda) are easier to verify. Add a paper, model, or repo link to the others where public (for example the Hugging Face models, the eval platform repo if open-sourced).
6. **Check internal figures before publishing.** Several entries describe production-scale numbers (343B words, 99 machines, 600K DPO pairs). If these are internal, check your employer's publication policy before they go on a public page.
7. **Vulnerability detection entry.** It is dated Oct–Nov 2026 and describes evaluation results (86 of 207, 41.5%; 66% on CyberGym). Confirm the benchmark numbers and whether a paper or preprint exists to link. Consider marking it "Preprint" or "Under review" if it is not published.
8. **Jais entry bullets.** Five bullets describe roles. Consider a one-line "My role" statement at the top and 2–3 concrete results.
9. **Nanda entry.** The "Evaluation" bullet is a strong, specific contribution. Lead with it, or put it in a separate "My contributions" line.
10. **Math reasoning.** "Numerical solvers" bullet is niche but concrete. Keep it.
11. **Weather downscaling (2024).** It is the oldest and least related to LLMs. Consider moving it to a "Earlier" group or a short paragraph.
12. **Add a filter or tag line.** Tags such as `Evaluation`, `Training`, `Data`, `Infra` would let a visitor scan by skill. Keep to 3 to 4 tags.
13. **Chart or table for metrics.** The vulnerability and eval results would read better as a small table (benchmark, metric, result). Keep it simple: no charts unless they add information.

---

## 5. Publications tab

**Current:** 13 entries in reverse chronological order. Each has year, title, authors and venue, and PDF/BibTeX/Code links. Local PDFs for the PhD dissertation and the 2017 ICDAR paper are served from `files/`.

1. **Group by type.** Suggested groups: "2026", "Preprints", "Earlier". Or group by theme: "LLMs for Arabic and Hindi", "Discourse and anaphora", "Other". Pick one.
2. **Mark your name consistently.** Your name is bolded via `.me` in most entries, but the 2026 and 2025 entries do not have it. Check every entry. The 2026 entries show "Anwar et al." and "Singh et al." with no `.me` marker, which may be correct if you are not first or senior author on those papers, but confirm the author lists against the ACL Anthology pages.
3. **Add your role where relevant.** For example "Contributor", "Co-author", or "Core contributor" for large model papers. This is useful for a senior applied scientist, and it avoids overclaiming.
4. **Add a citation count and Scholar link.** A single line linking to Google Scholar with the count keeps the list honest and current.
5. **PETRA (arXiv 2606.24346).** The entry has no venue, and the author list is missing. Add authors and status (preprint, submitted, or accepted).
6. **Use the same BibTeX source of truth.** Some BibTeX links point to ACL Anthology, some to HAL, and two are local files. Generate the BibTeX from one source or accept the mix and label it.
7. **Add abstracts behind a disclosure.** A `<details>` element with a one-paragraph abstract adds value without clutter.
8. **Links are visually noisy.** Use icon-plus-text buttons (PDF, BibTeX, Code) with consistent styling.
9. **Missing entries.** Check Scholar and the ACL Anthology for any other papers, including workshop papers and the Jais 1 and 2 technical reports.
10. **Search or filter.** Not needed for about 13 items. Revisit when the list passes 25.

---

## 6. Writing tab

**Current:** one Medium article, with a single item in the list.

1. **Thin tab.** One item makes the tab look unfinished. Options: (a) add a short intro line and the Medium article, plus any other pieces; (b) merge Writing into About or Publications until there is more to show; (c) add a "Talks and posts" list including talks, blog posts, and the Hugging Face model cards.
2. **Add a date and a one-line summary** to the Medium entry. "Medium" in the meta line gives no date.
3. **Link the author profile** ("More on Medium") so visitors can find the rest.
4. **Consider an RSS feed** if you post regularly. Otherwise skip.
5. **Consider Hugging Face model cards and GitHub repos** as "Writing" items if you want the tab to cover technical output, not just essays.

---

## 7. CV tab

**Current:** a box with two rows, "Short CV (PDF)" and "Full CV (PDF)", both marked "Link coming soon". The links point to `#cv-short` and `#cv-long`, which triggers the routing bug in section 2, item 1.

1. **Link the CVs now.** `files/OnkarCV.pdf` (108 KB) and `files/OnkarPanditCV.pdf` (268 KB) are already in the repo. Decide which is short and which is full, then point the links at `files/...`. This is the single most useful fix on the page.
2. **Check both PDFs before linking.** They are dated 1 Apr 2025, which is older than the current site content (2026 papers, Jais 2). Update the CV first or add a "Last updated" date to the link row.
3. **Remove the placeholder class and `aria-disabled`** once the links are live.
4. **Show file size and date** next to each link, for example "PDF, 268 KB, Dec 2026". Useful for recruiters and academics.
5. **Add a "Print or save as PDF" note** if the CV tab also gets a web version. Optional.
6. **Consider an inline summary** of the CV (three lines on experience and education) so visitors do not need to open the PDF to decide.
7. **Add a contact prompt.** "For a full list of publications, see Publications, or email me." Keep it to one line.

---

## 8. Prioritised implementation order

**P0: fix now (small, high value)**
1. Link the two CV PDFs and remove the placeholder routing (section 7, item 1; section 2, item 1).
2. Confirm "Jais 3 (October 2026)" and the Hugging Face link text (section 2, items 6–7).
3. Add `.gitignore` for `.idea/` and `.DS_Store` (section 2, item 15).
4. Remove the unused `onkar_dp_mahabaleshwar.jpg` and the unused CSS classes (section 2, items 3 and 13).

**P1: content and credibility (medium effort)**
5. Standardise status tags and the voice across Work (section 2, items 5 and 9; section 4, item 4).
6. Group Publications and mark author roles and missing author lists (section 5, items 1–2, 5).
7. Add dates and a "last updated" line to About and Writing (section 3, item 2; section 6, item 2).
8. Verify every number and "state-of-the-art" claim (section 2, item 11; section 4, item 6).

**P2: SEO, accessibility, and polish (small to medium effort)**
9. JSON-LD Person schema, `robots.txt`, `sitemap.xml`, better `og:image` (section 2, items 19–21).
10. SRI hashes or self-host icons; remove the email from plain HTML (section 2, items 16, 23).
11. Focus management and heading order fixes (section 2, items 4 and 25).
12. Dark mode and print stylesheet (section 2, items 28–29).

**P3: nice to have**
13. Timeline on About; tag filter on Work; abstracts on Publications; Writing expansion; consent notice if needed.

---

## 9. Verification to run after each change

Per CLAUDE.md, show the commands and results. Suggested checks for this static site:

```bash
# Serve locally and open the page
cd /Users/onkar.pandit/PycharmProjects/oapandit.github.io && python3 -m http.server 8000

# HTML validity (needs Node)
npx --yes html-validate index.html

# Broken local links and anchors
grep -o 'href="[^"]*"' index.html | sort -u

# Check CV and publication PDFs resolve
for f in files/OnkarCV.pdf files/OnkarPanditCV.pdf files/onkar_pandit_phd_dissertation.pdf files/eyegaze.bib; do test -f "$f" && echo "OK $f" || echo "MISSING $f"; done
```

Manual checks:
- Click each tab, then the browser back button. Confirm the active tab and scroll position.
- Click the CV links. Confirm they open the PDF, not About.
- Load with JavaScript disabled. Confirm all sections show in order.
- Check at 375px and 1280px width. Confirm no horizontal page scroll (the tab bar scrolls by design).
- Run Lighthouse (accessibility and SEO) before and after P0 and P1.

---

## 10. Open questions for you

1. Which CV is "short" and which is "full"? The two PDFs are `OnkarCV.pdf` and `OnkarPanditCV.pdf`.
2. Are the textbook PDFs in `files/` meant to be public? If not, they should leave the repo.
3. Is Jais 3 released or planned? The label says October 2026.
4. Do you want Writing to stay as a tab, or merge it into another tab until there is more content?
5. Do you want analytics and a consent notice, or should Google Analytics be removed?
6. Are the vulnerability-detection results ready for public display, and is there a preprint to link?
7. Should the live site at oapandit.github.io be re-checked against this branch before work starts? This plan assumes the local redesign branch is the target.
