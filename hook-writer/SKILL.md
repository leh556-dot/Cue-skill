---
name: hook-writer
description: 모든 소셜 콘텐츠의 첫 줄(훅) 작성 — 캡션 첫 줄, 영상 첫 3초, 캐러셀 표지, 스레드 오프너, 유튜브 제목, 이메일 제목. "훅 써줘", "첫 줄", "제목" 요청 시 사용.
---

# hook-writer — 모든 소셜 콘텐츠의 첫 줄(훅) 작성

Adapted from [socai-io/skills](https://github.com/socai-io/skills)
(hook-writer skill in that repo, MIT, verified 2026-11-23; upstream commit
6e30eeb2f673) for Muse, a solo-operator agent. Upstream ships
`references/` (mechanisms, formats, scoring, examples) and `evals/`;
per workspace rules no upstream files besides the SKILL.md text are
installed — the mechanism taxonomy, format cutoffs, scoring rubric, and
one worked example are folded into this file. Applies to 실속템
captions, Reels/Shorts/TikTok openings, carousel covers, thread
openers, YouTube titles, and email subjects. Standing workspace rules
(free-only, no invented numbers, no fake proof) take precedence.

## What this skill does

Write the hook — the opening that earns attention — for any social
content: a caption's first line, a video's first three seconds, a
carousel cover slide, a thread opener, a YouTube title, or an email
subject. Run when the user says "write a hook," "hook for this,"
"opening line," "first three seconds," "cover slide," "make this
scroll-stopping," or when good content keeps getting ignored. This
writes the opening itself — for full captions or full video scripts, use
the relevant skill and use this one for the opening.

Two ideas run through everything here:

1. **A hook works by opening a gap.** Curiosity, tension, stakes,
   dissonance, self-relevance — the hook creates something the reader
   *needs to resolve*, and the only way to resolve it is to keep going.
   Hooks are about the **mechanism**, not the template. "The secret to X
   nobody tells you" is a dead template because it names a mechanism
   (curiosity) without earning it.
2. **A hook is a promise, and the content must pay it off.** A hook that
   overpromises wins the tap and loses the trust — and platforms punish
   the bounce that follows. The strongest hooks are *extracted from the
   truth of the content*, not bolted on top of it.

## Step 0 — Read the foundation first

Know the user's voice before writing: how they talk, their fingerprint
phrases, and their "never" list (words, tones, and moves they never use).
A hook in the wrong voice still fails. If no voice notes exist, ask for
samples of their own content first and infer the voice.

## Step 1 — Pin the format and its cutoff

A hook for a caption first line is not a hook for a video's first three
seconds. Identify the format and the constraint it imposes:

| Format | Cutoff | Channels | The hook's job |
|---|---|---|---|
| Caption | ~125 ch (IG), ~140 (LinkedIn), ~80 (Facebook) | text | earn the "…more" tap |
| Short video | 1–3 sec | visual + verbal + text | stop the thumb, muted |
| Carousel cover | a glance | words + visual | promise the swipe |
| Thread opener | first post (≤280 ch on X) | text | promise the thread |
| YouTube | title + thumbnail | text + visual | earn the click, honestly |
| Email | ~30–40 ch subject | subject + preview | earn the open |

Format craft notes:

- **Caption:** front-load the gap; cut every warm-up word. No greeting,
  no "Happy Monday," no describing the image. Test: read only the first
  line, truncated at the cutoff. Would a stranger tap "…more"?
- **Video:** must work muted — on-screen text + visual carry the hook for
  sound-off viewers. Open in motion or on a striking frame; no logo, no
  slow intro, no "Hey guys." The first spoken sentence is a hook
  mechanism, not a greeting. Deliver the verbal line **and** the
  on-screen text **and** a note on the opening visual.
- **Carousel cover:** one idea, big and clear, legible at thumbnail size.
  Promise the payoff the carousel delivers ("5 hooks that actually work
  →"). The cover sells the swipe; the slides do the work.
- **Thread opener:** promise the thread's through-line and payoff so
  people commit to reading down. Tease the destination without giving it
  away.
- **YouTube:** title + thumbnail together — they should add up to more
  than either alone, not repeat each other. Curiosity + clarity. Avoid
  pure clickbait the video doesn't deliver — retention is the real
  ranking signal.
- **Email:** specificity or curiosity, short. Use the preview line to
  extend the subject's gap, not waste it on "view in browser."

Cutoffs and specs shift; treat the principles as durable and re-verify
exact numbers when a platform changes.

## Step 2 — Find the hook *in the content*

Don't invent a hook and hope the content matches. Mine the actual
material for its strongest raw element: the most **surprising** fact or
result, the highest **stakes** or cost, the most **specific** number or
detail, the sharpest **point of view**, the most **relatable** moment.
That element is the hook's raw material. This is what keeps hooks
truthful and makes them feel earned rather than baited.

## Step 3 — Generate many, across different mechanisms

Write **5–10 candidate hooks**, deliberately using *different mechanisms*
from the taxonomy below. Variety is the point — the goal is to find the
strongest angle, not to reword one idea ten times.

### The 11 mechanisms (folded from upstream references/mechanisms.md)

1. **Curiosity gap** — open a loop; promise an answer they stay for.
   *Why:* an information gap creates an itch we're driven to scratch.
   *Example shape:* "The reason this post outperformed everything else
   has nothing to do with the photo." *Failure mode:* vague tease with no
   real payoff ("you won't believe what happened").
2. **Contrarian / pattern interrupt** — say the opposite of what the
   reader expects. *Why:* a violated expectation demands resolution.
   *Example:* "Posting every day is hurting your account." *Failure
   mode:* contrarian for its own sake. The take must be true and
   defensible.
3. **Stakes & cost** — lead with what's at risk or what something cost.
   *Why:* loss aversion — we attend to threats more than equivalent
   gains. *Example:* "This one line in our contract cost us $40,000."
   *Failure mode:* invented or inflated stakes.
4. **Specificity & numbers** — an exact, almost oddly specific number or
   detail. *Why:* specificity signals truth and itself provokes
   curiosity. *Example:* "We deleted 80% of our features and revenue
   went up 12%." *Failure mode:* round, generic numbers or fake
   precision. The number must be real.
5. **Identity / callout** — name the exact person the content is for.
   *Why:* self-relevance — we instantly attend to things about us.
   *Example:* "If you're a founder doing your own payroll, stop."
   *Failure mode:* calling out "everyone."
6. **In-media-res story** — drop into a scene already in motion, no
   setup. *Why:* narrative transportation — an unfinished moment creates
   tension. *Example:* "It's 11pm and I'm refreshing Stripe for the
   fourth time tonight." *Failure mode:* starting with backstory instead
   of the moment.
7. **Mistake / negativity** — lead with the error, the "don't," the
   failure. *Why:* negativity bias. *Example:* "I've been writing hooks
   wrong for three years. Here's the fix." *Failure mode:* pure negativity
   with no payoff or lesson.
8. **Transformation / before → after** — hold up the gap between two
   states. *Why:* we're wired for progress narratives. *Example:* "From
   200 to 40,000 followers without posting daily. Here's what changed."
   *Failure mode:* a transformation so dramatic it reads as a scam.
   Believable beats impressive.
9. **Question** — a sharp, self-relevant question the reader can't help
   answering in their head. *Why:* open loop + self-reference.
   *Example:* "What's the one task you open 14 tabs to avoid?"
   *Failure mode:* generic or yes/no questions.
10. **Timeliness / FOMO** — tie the hook to right now. *Why:* relevance
    plus mild scarcity raises the cost of scrolling past. *Example:*
    "Everyone's switching to ___ this week. Here's why it's mostly hype."
    *Failure mode:* manufactured urgency with no real time element.
11. **Authority / social proof** — lead with credible proof. *Why:* proof
    lowers skepticism before it starts. *Example:* "After analyzing 1,000
    of our posts, one pattern explained the top 5%." *Failure mode:*
    vague authority ("trusted by industry leaders").

**Choosing by goal:** reach/shareability → contrarian, story, relatable
specificity. Comments → question, contrarian. Saves/authority →
specificity, authority, mistake-lesson. Conversion/trust →
transformation, authority (with real proof). When stuck, draft one hook
each from curiosity, contrarian, specificity, story, and stakes.

**For video, the hook is three channels at once** (visual + verbal +
on-screen text, muted-first). The visual hook — motion, a pattern
interrupt, a striking or mid-action frame — often outweighs the words.

## Step 4 — Score and select

Score each candidate 0–2 on each dimension (0 = no, 1 = partly, 2 =
yes). The winner is rarely the cleverest — it's the one that clears
every line.

| Dimension | The question |
|---|---|
| **Gap** | Does it open a real curiosity/tension/stakes gap a stranger needs to close? |
| **Specificity** | Is there a concrete number, detail, or claim — not a vague tease? |
| **Truth** | Does the content actually pay this off? (No bait-and-switch.) |
| **Fit** | Does it land inside the format's cutoff / first 3 seconds? |
| **Voice** | Does it sound like them — fingerprint hit, "never" list respected? |
| **Pull** | Read cold: would a stranger *need* the next beat? |

**Truth and Pull are pass/fail gates.** A hook that overpromises (Truth
= 0) is disqualified no matter how compelling. A hook that doesn't make
you need the next beat (Pull = 0) isn't a hook yet.

Fast scoring pass: (1) Would a stranger need the next beat? (no → cut
it) (2) Is the content going to deliver this? (no → cut it) (3) Is it
specific? (no → sharpen or cut) (4) Does it sound like them? (no →
rewrite in voice). What survives all four is the shortlist.

**Anti-patterns — delete on sight:** throat-clearing ("In today's
video…", "So I've been thinking about…"); greetings ("Hey everyone!",
"Happy Monday!"); describing the asset ("Here's a photo of our team…");
vague tease ("You won't believe this."); overpromise/clickbait; giving
away the payoff in the first line; too-broad address ("Attention
everyone…"); template-by-rote in an obviously borrowed voice.

## Step 5 — Tune to format and voice; confirm the payoff

Polish the winner for the format (cut to the caption cutoff; add the
visual + on-screen text for video; make the carousel cover legible at a
glance). Re-check it sounds like the brand. Confirm the content actually
delivers what the hook promises — if it doesn't, change the hook, not
the truth.

## Deliver options, recommend one

Give the user **2–3 distinct hooks** built on different mechanisms, then
recommend one with a one-line reason tied to the goal/format. Real
alternatives beat a single take, and seeing different mechanisms helps
the user feel why one lands hardest.

## Quality bar — self-check

- Does the hook open a **gap** a stranger needs to close?
- Is it **specific** (a real number, detail, or claim), not vague?
- Is it **true** — does the content pay it off without a bait-and-switch?
- Does it land **inside the format's cutoff** (chars, or the first 3
  seconds)?
- Does it **sound like them** (fingerprint hit, "never" list respected)?
- Did you generate several mechanisms and pick the strongest, not settle
  for the first?

If it doesn't pass "would a stranger need the next beat?", it isn't a
hook yet.

## Edge cases

- **Thin or vague content:** ask what the single most surprising /
  highest-stakes element is. Don't fabricate a hook the content can't
  support.
- **Nothing surprising in the content:** that's a content problem, not a
  hook problem — say so, and either find the relatable angle or suggest
  sharpening the post itself.
- **Sensitive/regulated topics:** no fear-mongering, no overstated
  claims; respect the brand's compliance guardrails even in the opening
  line.
- **Video, muted-first:** the on-screen text and the visual must hook on
  their own; assume sound off.
- **Tempted to overpromise for reach:** don't. A truthful, slightly less
  sensational hook that the content delivers beats a viral-bait line that
  burns trust and bounces.

## Worked example (folded from upstream references/examples.md)

**The content:** a post about deleting a feature the team spent six
months building because nobody used it; the fix (a "boring" feature)
became the most-used one in two days. **Raw material:** the surprising
numbers (6 months → 2 days), the stakes (wasted work), the contrarian
lesson (build less).

**Generate across mechanisms:**
1. *Specificity:* "Six months to build. Two days to replace. Nobody
   noticed the first one."
2. *Mistake:* "I spent six months building a feature nobody asked for.
   Classic."
3. *Contrarian:* "Shipping more features is making your product worse."
4. *Curiosity:* "The feature we deleted today taught me more than the one
   we shipped."
5. *Stakes:* "We torched six months of work in one commit this morning."
6. *Question:* "What's the feature you keep building because customers
   'ask' for it?"

**Score:** All are on-voice and true. #1 and #2 have the strongest
specificity and pull and land well inside the ~125-char cutoff. #3 is a
strong contrarian but slightly less true to *this* post. #6 is good if
the goal is comments. **Pick:** #2 for reach (self-deprecating, on-voice,
instant story), #6 if the goal is comments. Recommend #2.
