---
name: article-writing
description: 장문 아티클 집필 (answer-first + 온페이지 검수) — 네이버 블로그, 티스토리, 워드프레스, 블로거용 긴 글을 처음부터 끝까지 쓰고 온페이지 검수까지 한다.
---

# article-writing — 장문 아티클 집필 (answer-first + 온페이지 검수)

Adapted from [ericrisco/rsc-harness](https://github.com/ericrisco/rsc-harness)
(skills/article-writing, MIT — upstream commit 28a51a91, 2026-11-18)
for Muse, a solo-operator agent. Upstream writes one long-form article end
to end (prose plus its on-page surface) and lints it with
`scripts/verify.sh` (structure + banned-phrase checks) against two
reference files (`references/on-page-seo.md`, `references/ai-tell-banlist.md`).
This file folds the upstream SKILL.md and the verify.sh checks (read and
converted into a manual review procedure below — **the script itself is not
installed**) into one self-contained procedure and re-points it at this
business: a one-person online business (Raun / 라운) writing 실속템
(Silsoktem) review articles for Naver blog, Tistory, WordPress and Blogger,
plus 라운 연애 타로 (Raun Tarot) blog posts. Upstream scripts/code are not
included; this is text only. Standing workspace rules (free-only, no
invented numbers, no fake proof, prices are Raun's decision only) take
precedence.

## When to use

Write one long-form article end to end — answer-first lede, question-shaped
headings, plus its on-page surface (title, meta, slug, FAQ, Article/FAQPage
JSON-LD) — or fix a draft that buries the answer or reads AI-padded.

## When NOT to use

- Keyword research, SERP tracking, technical SEO, deciding which topics to
  target — topic/keyword work, not this skill.
- Editorial calendar, topic-cluster plan, pipeline across many pieces —
  planning work, not this skill.
- The reusable brand tone-of-voice spec — defined separately, not here.
- A conversion landing or sales page (hero, offer, CTA) — different
  deliverable.
- An email newsletter issue (subject line, send) — see
  `email-marketing-bible`.
- Product docs, API reference, software how-tos — different deliverable.
- A customer outcome story / narrative — different deliverable.

Rule: if the deliverable is not *one publishable article*, you are in the
wrong skill.

## Start from intent, not a word count

Before you write a sentence, read the top of the SERP for the target query.
Name two things: the **dominant intent** (informational, transactional,
comparison, navigational) and the **winning format** Google already rewards
(listicle, step guide, definition + table, comparison). Match that format —
fighting the shape Google already chose loses.

Then set depth from intent, not from a number you were handed. The
first-page Google average is ~1,447 words across 11.8M results (Backlinko)
— a *descriptive average*, never a target. Thoroughness and intent
satisfaction rank, not length. Padding a 600-word answer to 2,000 to "look
thorough" dilutes it and reads as filler. Cutting a guide to 800 words
leaves the query half-answered. Length follows the question.

| Intent | Typical depth | Shape |
|---|---|---|
| Simple how-to / quick answer | 400–800 words | Direct answer, short steps, one image |
| Standard informational post | 1,500–2,000 words | Answer-first lede + question H2s |
| Comprehensive guide | 1,700–2,500 words | Full subtopic coverage, tables, FAQ |
| Pillar page | 2,500–5,000 words | Hub with two-way cluster links |

## The answer-first lede

The first ~200 words must directly and completely answer the primary query.
Lead with the answer (TL;DR-first / inverted pyramid), then expand. This is
the structure that wins featured snippets and AI Overview citations — and
with zero-click hitting ~60% of searches (2024) and AI Overviews appearing
in ~13% of queries (May 2025), being the extracted answer matters more than
the click. If the query is a question, the H1 or first H2 should *be* that
question and the next sentence should answer it.

Bad — warms up for three paragraphs before answering: "Composting has become
increasingly popular in recent years as more people look for sustainable
lifestyle choices. Many city dwellers assume they can't participate because
of limited space. But is that really true? Let's explore the fascinating
world of urban composting and find out together."

Good — answers in the first two sentences, then expands: "Yes — a sealed
countertop bokashi bin or a small worm bin (vermicomposting) lets you
compost food scraps in a flat with no yard and no smell. Bokashi ferments
scraps in ~2 weeks; a worm bin yields finished compost in 3–6 months. Here
is how to choose between them and set one up in a 60×40 cm footprint."

실속템 adaptation: the lede answers the buying question first — which
product, for whom, at what price band, and the one-line verdict — then the
evidence (specs compared, review analysis, price check). Never open with
market background or a generic "요즘 가습기가 인기입니다" warm-up. For
타로 posts, the lede answers the reading question first (the card's direct
answer), then the interpretation.

## Outline as a question map

Build the skeleton from real subtopics, not from what you feel like writing.

- **One H1**, matching the primary query or its close paraphrase.
- **H2/H3 are questions or named subtopics** that mirror the SERP's "People
  also ask", related searches, and the headings competitors share — plus the
  gaps they all miss (that gap is your edge).
- **One idea per heading.** A heading that needs an "and" is two headings.
- Headings are subtopics, not slogans: `## How much does a standing desk
  cost?` not `## The Price Question`.

Why question-shaped headings: only ~38% of pages cited in AI Overviews rank
top-10, so clean, extractable, question→answer structure can win citations
without traditional authority. Make every section answerable on its own.

## Drafting for depth and E-E-A-T

Google does **not** penalize AI-assisted content as such. It penalizes
*scaled content abuse* — high-volume, no-editorial-review, thin,
no-first-hand-experience pages. The March 2026 core update named scaled
content abuse a primary target; offending sites saw 50–80% traffic drops.
The defense is not avoiding AI; it is genuine value, depth, and human review.

So every draft earns its keep with E-E-A-T (Experience, Expertise,
Authoritativeness, **Trust** — Trust is the load-bearing member):

- **First-hand experience** — a thing you tested, measured, or saw. "We ran
  the worm bin for 90 days and weighed the output" beats "worm bins are
  effective". For 실속템: state honestly what was tested vs what is review
  analysis / price comparison / spec research — never label untested
  products as "내돈내산 후기".
- **Original data or insight** — a number, comparison, or angle not already
  on page one.
- **Credible cited sources** for claims you did not generate yourself — link
  them inline.
- **Clear authorship** — a named author with relevant standing, not "admin".
- **Match intent over keyword density.** Answer the question fully; the
  keywords fall out naturally. Never stuff.

Run a human-review pass before ship. If nothing in the draft could only have
been written by someone who actually knows the topic, it is thin — add
experience or do not publish.

## The on-page surface

Every article ships with these. Keep them in the file's front-matter or a
clearly labelled block so they can be checked against the manual procedure
in §"Manual verification" below.

- **Title tag**: 50–60 characters / under ~580–600 px desktop (~480 px
  mobile). Put the primary keyword in the first ~30–35 characters. Titles
  of 51–55 chars are rewritten by Google least often.
- **Meta description**: 140–160 characters (desktop ~920 px ≈ 158 chars;
  mobile cuts at ~120). One to three sentences, lead with the value. It
  does not rank, but it drives CTR and is often the snippet AI engines echo.
- **H1**: exactly one, matching the query.
- **Slug**: short, lowercase, hyphenated, keyword-bearing, no stop-word
  noise — `/compost-in-apartment` not
  `/how-to-start-composting-in-your-apartment-today`.
- **FAQ block**: 3–6 real questions from "People also ask", each answered
  in 2–4 sentences.
- **JSON-LD**: copy-ready `Article`/`BlogPosting` + `FAQPage` (JSON-LD
  only — never microdata). The JSON-LD must describe what is actually on
  the page; schema that does not match visible content is a quality flag,
  not a win.

### Platform notes (adaptation)

- **Naver blog**: no per-post meta description or JSON-LD control — the
  title, the first lines of the body, and the heading structure carry the
  on-page work. Title/meta/JSON-LD checks below apply to the draft's
  record, not to Naver's publishing form.
- **Tistory / WordPress / Blogger**: title tag, meta description, slug and
  JSON-LD all apply as written above.
- **Korean titles**: the 50–60 character band is written for Latin text.
  Count characters, not bytes; a Korean character takes about twice the
  display width of a Latin one, so check the rendered title against
  truncation in the actual SERP preview rather than trusting the count
  alone.
- **Symbols / emoji 0% in titles — our house rule, scoped:** no symbols or
  emoji in **Tistory, WordPress and Blogger post titles**. (Naver blog
  titles follow Naver's own conventions and Raun's per-post decision; the
  0% rule does not extend there unless Raun says so.)

## Internal links and topical authority

Place **3–5 contextual internal links** in the body of a standard article
(more only for a long-form pillar). Rules:

- **Descriptive anchor text** — `worm bin setup guide`, never `click here`
  or a bare URL.
- Keep priority pages within ~3 clicks of the post.
- For a pillar, link **two ways**: pillar → each cluster article and each
  cluster article → pillar. That two-way map is the topical-authority
  signal AI engines read.

You insert the link *slots* and anchors that fit this article. Deciding the
*cluster structure* — which pillar owns which clusters across the site — is
planning work, not this skill's job.

## Cut the AI tells and the fluff

Do one ruthless pass: **delete every sentence that adds no fact.** If a
sentence could sit in any article on any topic, it is filler.

Banned on sight (short sample): "In today's fast-paced world", "It's
important to note that", "When it comes to", "Let's dive in", "the world
of X", "navigating the landscape of", "unlock the power of", "in
conclusion". The upstream banlist file is the single source the upstream
lint greps against; the manual procedure below reproduces its checks.

Korean equivalents (adaptation — lint these the same way): "빠르게 변화하는
현대 사회에서", "오늘날 ~가 중요해지고 있습니다", "~에 대해 알아보겠습니다",
"~의 세계로 빠져봅시다", "결론적으로", "다양한" filler, "정말" padding, and
any sentence that restates the heading without adding a fact.

Bad — 28 words, zero facts: "In today's fast-paced world, it's important to
note that choosing the right standing desk can really make a difference when
it comes to your health." Good — 19 words, three facts: "A standing desk
adjustable from 70–120 cm fits users 1.5–2.0 m tall and cuts the lower-back
load reported across sit-all-day workdays."

## Manual verification (from upstream scripts/verify.sh — script NOT installed)

Upstream `verify.sh` is a read-only lint of structure and banned phrasing,
not a judge of whether the content is *good*. Run these six checks by hand
on every draft. Bands below reproduce the script's pass / warn / fail logic.

1. **Title length.** Find the `title:` line (front-matter or labelled block).
   50–60 chars = pass; 45–65 = warning (outside the band, inside tolerance);
   anything else = fail, rewrite. No `title:` line = warning (cannot check).
2. **Meta description length.** Find the `meta_description:` line.
   140–160 chars = pass; 120–170 = warning; anything else = fail, rewrite.
   No meta line = warning (cannot check). Skip only for Naver-only drafts
   (see Platform notes) — and say so in the check record.
3. **Headings.** Exactly one H1 = pass, anything else = fail. At least two
   H2s = pass, fewer = fail.
4. **JSON-LD.** A JSON-LD block with `@type` `Article`/`BlogPosting` =
   pass. A JSON-LD block without that type = fail. No JSON-LD block at all
   = fail (Tistory/WP/Blogger). If an FAQ section exists, a matching
   `@type` `FAQPage` block is required — FAQ without FAQPage = fail.
   Skip only for Naver-only drafts — and say so in the check record.
5. **Internal-link slot.** At least one internal link (relative/site path
   or anchor target, not an absolute external URL) = pass; none = warning
   (target 3–5 contextual internal links).
6. **Banlist scan.** Search the draft for every banned phrase in §"Cut the
   AI tells" (English list + Korean list), case-insensitive, literal match.
   0 matches = pass; any match = fail — rewrite the flagged lines. This
   check never passes by deleting the list: if a banlist phrase is
   genuinely needed (e.g. quoting a source), flag it in the check record
   instead of silently keeping it.

Record the result as PASS / PASS with warnings / FAIL with the failing
check named. A FAIL blocks the ship checklist. A lint pass does not mean
the content is good — that is the human review's job, and yours.

## Anti-patterns

| Anti-pattern | Why it fails | Do instead |
|---|---|---|
| Padding to hit a word count | Dilutes the answer; reads as filler | Set depth from intent; ~1,447w is an average, not a target |
| Intro that warms up before answering | Loses snippets, AI Overviews, and ~60% zero-click readers | Answer the query in the first ~200 words |
| Keyword stuffing for density | Reads spammy; Google rewards intent match, not density | Answer fully; keywords fall out naturally |
| H2s that are slogans, not subtopics | Not extractable; misses People-also-ask citations | Question-shaped, one idea per heading |
| No named author or cited sources | Thin E-E-A-T; vulnerable in core updates | Add first-hand experience, data, citations, an author |
| FAQ with no FAQPage schema (or schema ≠ visible content) | Not machine-readable; mismatched schema is a quality flag | Ship matching `FAQPage` JSON-LD describing on-page Q&As |
| Generic AI-tell prose | Flagged as scaled, low-value content | Run the banlist + delete-no-fact-sentence pass |
| Ignoring the SERP's winning format | Fights the shape Google already rewards | Match the dominant format, then beat it on depth |

## Ship checklist

- [ ] Answer-first lede — primary query fully answered in first ~200 words
- [ ] Exactly one H1; at least two question-shaped H2s
- [ ] Title 50–60 chars (keyword early); meta 140–160 chars
- [ ] JSON-LD present with `@type` `Article`/`BlogPosting`; `FAQPage` too if an FAQ section exists
- [ ] At least one contextual internal-link slot with a descriptive anchor (target 3–5)
- [ ] AI-tell / fluff banlist scan is clean
- [ ] Depth matches intent; first-hand experience or original data present; author + sources named
- [ ] Manual verification (§"Manual verification") recorded as PASS or PASS with warnings — no FAIL

## Standing rules for this business

- Korean output unless the audience is explicitly English-speaking.
- Never invent prices, specs, review counts, or test results. Unverified =
  mark it, don't smooth it over. Prices are Raun's decision only — a draft
  quotes current list prices from the sheet, never a changed price.
- 실속템 honesty rule: products not personally tested are labelled
  review analysis / price comparison / spec research — never "내돈내산 후기".
- Symbols/emoji 0% in Tistory, WordPress and Blogger post titles
  (house rule, scoped as above).
- A draft is a draft: it does not publish or post anything. Publication is
  Pickle's job via the sheet, or Raun's.
