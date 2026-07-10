# KnowSure — Business Model Context

Local reference file. Read alongside KNOWSURE_KNOWLEDGE.md (brand/character/Higgsfield-technique
reference). This file covers the *business* side — why the series exists, who it's for, and how
it's meant to make money — so scripts, prompts, and pipeline decisions stay aligned with the
actual goal, not just content quality.

---

## 1. What the business actually is

KnowSure is not a YouTube channel that happens to be about insurance — it's an **insurance
education content library**, built with AI video, aimed at eventual **B2B licensing to carriers
and MGAs**. The public social channels (YouTube, TikTok, Instagram, LinkedIn) are the proving
ground, not the end goal: they demonstrate format, production quality, and audience pull before
any licensing conversation happens.

**The thesis, in plain terms**: insurance education is boring and expensive to produce well.
KnowSure's bet is that (a) a lesson-by-lesson web-series format — recurring characters, running
storylines, conversational teaching rather than a lecture — makes the material genuinely
watchable, and (b) AI generation (Higgsfield) makes that format producible at a fraction of
traditional animated-training-video cost, at a speed traditional studios can't match. The
competitive edge isn't "insurance content" or "AI video" alone — it's the combination: a format
worth watching, produced cheaply and fast enough to iterate on and scale.

Two-sided value:
- **B2C proof layer**: short, funny, algorithm-friendly episodes teaching P&C concepts. Builds a
  library, an audience, and evidence that AI-generated content can hold attention on a genuinely
  dry subject.
- **B2B end product**: the same library (or a purpose-built commercial/onboarding-training
  version of it) licensed to insurance carriers and MGAs for agent training, new-hire onboarding,
  or customer-facing education — categories that currently rely on expensive, slow-to-update
  compliance-style training content.

## 2. Team & roles

- **Imran** — CPCU-credentialed, works at Capgemini in the insurance practice. Owns content
  accuracy and season/chapter structure (see KNOWSURE_KNOWLEDGE.md §1 for the season map he
  built). His industry network (via CPCU and Capgemini) is the most credible near-term path to
  actual carrier/MGA conversations — treat "warm intro through Imran" as the default first move
  for any B2B outreach, ahead of cold outreach.
- **Navin Hotwani** — claims specialist. Owns platform and monetization research: YouTube/TikTok/
  Instagram monetization terms as they apply to AI-generated content specifically, and the shape
  of the eventual B2B/CE licensing offer.
- **Aayan Rehman** — MIS student (Binghamton), interning at Voya Financial. Technical lead: owns
  the generation pipeline, Higgsfield/Claude tooling, the KnowSure agent build itself, and cost
  management per episode (cost-per-video is a live variable, not fixed — track it).

## 3. Revenue model — two engines, both targeted at recurring revenue

**Confirmed direction (as of this update): the $10k/month target is meant to be built from two
combined engines, not sequential phases:**

1. **YouTube/platform ad revenue** — Partner Program / creator-fund revenue from public episode
   distribution. Naturally recurring once a channel is monetized and posting consistently, but
   scales with views, not deals — treat this as the higher-volume, lower-certainty-per-dollar
   engine. Contingent on AI-generated content's standing under current monetization policy (still
   unconfirmed — see Section 6).
2. **CE ("Continuing Education") deals** — licensing KnowSure content as continuing-education
   material that insurance agents/producers can use toward their license-renewal requirements, or
   selling it directly to carriers/MGAs/training platforms as CE-track content. This is the
   engine most likely to behave like real recurring revenue, since licensed agents need CE credits
   on a recurring (usually annual, state-by-state) cycle — but it carries a major open question
   before it can be counted on: **see Section 6, "CE accreditation path."** There is a real
   difference between (a) formally state-approved CE credit courses, which require going through
   each state's Department of Insurance / an approved CE provider (e.g., the way WebCE or Kaplan
   operate) — a slower, more regulated path — and (b) informal "CE-style" training content sold
   directly to a carrier/MGA for internal use, which doesn't require state accreditation but also
   doesn't carry the same recurring, agent-driven demand. Do not assume Section 3 revenue math
   works until this is resolved with the team.

B2B library licensing / custom-commission work (as originally scoped) still applies as a third,
less-recurring revenue shape — larger individual deals, but not naturally monthly. Track it
separately from the $10k recurring target rather than blending it in, unless the team decides
otherwise.

## 4. Go-to-market sequencing

- Phase 1: Ship Season 1 (Insurance Basics) as short-form public episodes to establish format and
  cadence.
- Phase 2: Use view/engagement data + the finished library as a portfolio when approaching
  carriers/MGAs directly.
- Phase 3: Build a custom/commissioned-content offer once at least one carrier relationship
  validates willingness to pay.

Logistical items still needed to launch publicly (unblock before Phase 1 goes live): logo, a
dedicated Gmail account, YouTube channel, LinkedIn page, Instagram account.

## 5. Assets already on hand

These exist and should be treated as ground truth — don't regenerate them from scratch:

- **Two character sheets**, already generated in Pixar style, one per KnowSure character (front/
  back, full-body + close-up panels, per the character-sheet prompt format in
  KNOWSURE_KNOWLEDGE.md §3.3). These are the identity anchors — use them to train Soul ID rather
  than re-describing the characters from text each time.
- **A `higgsfield-skill` file inside the `/knowsure` folder** — a skill/reference file covering
  Higgsfield-specific prompt technique in more depth than the summary in KNOWSURE_KNOWLEDGE.md
  §3. Any agent (Codex or Claude) working on KnowSure prompts should read that file directly
  alongside this one and KNOWSURE_KNOWLEDGE.md before generating shot prompts — it is the more
  detailed/authoritative source on Higgsfield mechanics specifically.

## 6. Open questions / risks to keep in view

**Resolved (as of this update):**
- Revenue target: $10k/month, recurring, 6-month timeline.
- Revenue shape: YouTube/platform ad revenue + CE deals (see Section 3) — not the original
  B2B-licensing-only framing.
- Near-term commercial stage: pre-sales, pre-video. Idea/pipeline-build stage. Imran's CPCU/
  Capgemini network is the identified warm path into carrier/MGA conversations once there's
  something to show.
- Automation posture: start manual. Every skill (scriptwriting, shotlisting, marketing, outreach)
  gets done by hand by the team first; it only gets handed to the agent once a human has proven
  the workflow, documented it as a repeatable SOP, and the agent has demonstrated it can execute
  that SOP at comparable quality. No premature automation of anything not yet proven manually.

**Still open — do not assume an answer:**
- **CE accreditation path** (the most consequential open question): does "CE deals" mean pursuing
  formal state-by-state CE-provider accreditation (slow, regulated, but durable/recurring by
  design), or selling CE-*styled* training content directly to carriers/MGAs without formal
  accreditation (faster to start, but doesn't carry the same built-in recurring agent demand)?
  This materially changes whether the 6-month/$10k timeline is realistic via the CE engine
  specifically — flag this early with the team rather than assuming either path.
- AI-generated content's standing under YouTube/TikTok monetization policy (Navin's research —
  don't assume favorable until confirmed).
- Budget/credit ceiling for Higgsfield generation — not yet set; expect this to be determined by
  trial and error rather than a fixed number up front. Track actual spend per episode so a real
  ceiling can be set once there's data, rather than guessing one now.
- Compliance/accuracy bar is higher for a B2B/CE training product than a public comedy short —
  factor this into the QA step in KNOWSURE_KNOWLEDGE.md §4 before this gets pitched to an actual
  carrier or submitted for CE accreditation.
