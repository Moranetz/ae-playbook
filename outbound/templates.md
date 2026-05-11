# Annotated outbound templates

> 12 templates across 4 recipient archetypes. Every template carries a **mechanism note** — what appraisal the recipient runs in the first 0.8 seconds of reading — and a **failure mode** that tells you when to stop sending it.

---

## The frame

Cold outbound is an appraisal-cascade test. A reader runs four sequential appraisals in the first second of opening the message:

1. **Relevance.** Does this concern me, specifically?
2. **Threat-or-opportunity.** Is the sender taking from me, or offering something?
3. **Credibility.** Is the sender someone whose attention is worth returning?
4. **Effort.** What does responding cost me?

A template that survives all four appraisals gets a reply. A template that fails any one of them gets archived. The job of an annotated template is to make each appraisal visible — so the operator can diagnose *which* appraisal failed when a sequence underperforms.

The two universal failures: **breaking the relevance test by leading with the seller's framing** (the prospect should feel the message is about them in the first six words), and **breaking the credibility test by signaling automation** (boilerplate openers, generic "I saw your post" hooks).

---

## Archetype 1 — Cold to founder (early-stage, post-seed, pre-Series-B)

### F1. The single-observable hook

```
Subject: Saw the [SPECIFIC FEATURE] release — one question on [SPECIFIC INTEGRATION]

[FOUNDER NAME] —

The way you shipped [SPECIFIC FEATURE] before [COMPETITOR'S EQUIVALENT] is the
kind of move I'm watching for at [YOUR COMPANY].

One question on [SPECIFIC INTEGRATION]: are you handling [SPECIFIC TECHNICAL
EDGE CASE] in-house, or routing it through [VENDOR CATEGORY]? Reason I ask —
we built [SPECIFIC SOLUTION] for [SIMILAR ARCHETYPE] last year and they pulled
[QUANTIFIED OUTCOME] out of it. Happy to send the architecture note if useful.

[SIGNATURE]
```

**Mechanism note.** The relevance appraisal is satisfied in the first line by naming the specific feature and the specific competitor — both verifiable signals that the sender read the founder's product, not their headcount. The credibility appraisal is satisfied by the second-paragraph technical specificity. Effort is held below threshold by the one-question structure and the optional "happy to send" — recipient can ignore without social cost.

**Failure mode.** Stops working if you over-rotate to the specific-feature opener and run out of feature-shipping founders to send it to. Reserve for accounts where you can name something the founder shipped in the last 30 days.

---

### F2. The mutual-third-party

```
Subject: [MUTUAL CONTACT] mentioned you — [SPECIFIC TOPIC]

[FOUNDER NAME] —

[MUTUAL CONTACT] sent your way when I was asking who in the [DOMAIN] space
was actually solving [SPECIFIC PROBLEM] rather than re-packaging it.

We built [SPECIFIC THING] for [ARCHETYPE]. The use case [MUTUAL CONTACT]
flagged for you was [SPECIFIC USE CASE WITH ONE-LINE CONTEXT].

If that maps to anything live at [COMPANY], a 15-minute look at how
[CUSTOMER WHO LOOKS LIKE THEM] used it would probably be worth it. If not,
no follow-up.

[SIGNATURE]
```

**Mechanism note.** Borrows credibility from the named third party (Cialdini liking + authority transfer). The "if not, no follow-up" line bypasses the threat appraisal by explicitly removing the cost of declining — which paradoxically increases reply rate (Brehm 1966 reactance reduction).

**Failure mode.** Only works with a real mutual contact who has actually mentioned the recipient. Fabricating this destroys the credibility appraisal *and* the relationship with the mutual contact. Do not stretch.

---

### F3. The pattern-observation

```
Subject: Pattern I'm seeing across [COMPANY ARCHETYPE]

[FOUNDER NAME] —

I've been on calls with 14 [ARCHETYPE] founders this quarter. The pattern
that keeps coming up: [SPECIFIC RECURRING PROBLEM]. About half of them are
solving it with [APPROACH A]; the other half don't know they have it yet.

[ONE-LINE CONTEXT ON WHY YOUR SOLUTION FITS THE PROBLEM.]

If [SPECIFIC PROBLEM] is live at [COMPANY], 15 minutes to compare notes
seems worth it. If you've already solved it, I'd want to hear how — that's
the more useful conversation.

[SIGNATURE]
```

**Mechanism note.** Trades on the operator's epistemic credibility (you've talked to 14 founders, you've seen a pattern, you're being honest about the bimodal distribution). The "compare notes" framing inverts the threat-or-opportunity appraisal — recipient hears information exchange, not a pitch. The "if you've already solved it, I'd want to hear how" line is a Voss accusation-audit-adjacent move (Voss 2016): it pre-empts the recipient's likely "we already have something" objection by treating that outcome as still useful to the sender, which lowers the cost of replying with that answer.

**Failure mode.** Requires that you have actually talked to ~14 relevant founders. If you haven't, the line is a lie and the credibility appraisal fails on the first reply where they probe you. Build the receipts before sending.

---

## Archetype 2 — Cold to CRO / VP Sales

### C1. The structural diagnostic

```
Subject: [SPECIFIC METRIC] question — saw [PUBLIC SIGNAL]

[CRO NAME] —

You posted [PUBLIC ARTIFACT — a hire, a quarterly result, a podcast] and the
line that stuck with me was [SPECIFIC QUOTE].

That maps to a structural pattern I see at [COMPANY ARCHETYPE] in the
[STAGE]: [SPECIFIC PATTERN]. The two leverage points I see are
[LEVERAGE A] and [LEVERAGE B].

If either of those is live, 25 minutes on the architecture would probably
be worth it. We've shipped this exact pattern at [COMPARABLE COMPANY] —
[QUANTIFIED OUTCOME WITH ATTRIBUTION].

[SIGNATURE]
```

**Mechanism note.** CROs run a sharper credibility filter than founders. The structural-pattern opening signals that the sender has frame-decomposed their world before pressing send. The two leverage points telegraph "I am pre-prepared for a substantive call." The 25-minute ask (not 15, not 30) signals expectation calibration — CROs notice when meeting-length guesses are professionally tuned.

**Failure mode.** Fails immediately if the "structural pattern" line is generic. CROs see this pattern weekly and will fail your credibility appraisal if the pattern doesn't survive 30 seconds of their own probing. Only send when the pattern is specific to *this* company's stage and motion.

---

### C2. The proof-by-counterexample

```
Subject: One thing [COMPETITOR] does better than [COMPANY]

[CRO NAME] —

This is the line you delete if it's not useful, but —

[COMPETITOR] is doing [SPECIFIC THING] in their motion that [COMPANY] is
not (publicly observable from [SIGNAL]). I don't think it's a strategy
gap; I think it's a tooling gap.

If your team is running [WORKFLOW], the [SPECIFIC THING] is roughly a
2-week wire-up with [YOUR PRODUCT]. The reason I think this is the
tooling gap and not the strategy gap is [SPECIFIC INFRASTRUCTURE CLUE
THAT YOU NOTICED].

Want me to send the wire-up note, or skip?

[SIGNATURE]
```

**Mechanism note.** Inverts the standard threat appraisal: instead of selling on what the recipient is missing, you're pointing out something a *competitor* has, which the recipient already cares about (loss-aversion against the competitor; Kahneman & Tversky 1979). The "you delete if not useful" hedge reduces effort cost and removes the reactance trigger. The closing binary ("send the wire-up note, or skip?") is a low-cost commitment device (Cialdini 1984 commitment-consistency).

**Failure mode.** Two ways. (a) You misread the competitor's motion and the CRO knows it. (b) You frame the competitor too aggressively and the CRO bristles. Both kill the credibility appraisal. Tune the competitor framing as observational, not adversarial.

---

### C3. The benchmark offer

```
Subject: [SPECIFIC METRIC] benchmarks for [COMPANY STAGE] — useful?

[CRO NAME] —

We just ran [SPECIFIC ANALYSIS] across [N] companies in the [STAGE]. The
spread on [SPECIFIC METRIC] is [SPECIFIC OBSERVATION].

[COMPANY] is roughly stage-matched to [N OF THOSE N] of them. If you want
the cut for that subgroup, I can send it — no strings, no follow-up
attached to receiving it.

If the cut surfaces something live at [COMPANY], we can talk then.

[SIGNATURE]
```

**Mechanism note.** Reciprocity primer (Cialdini 1984). The "no strings" line is critical — without it, the gift triggers the recipient's reactance, not their reciprocity (Brehm 1966). The reciprocity move is *only* effective when the reciprocity expectation is suppressed at the point of the gift. This is one of the most-misused moves in B2B outbound.

**Failure mode.** Requires the benchmark to be real and actually relevant. Generic "industry benchmarks" PDFs trigger the same archive reflex as a marketing email. The benchmark must be specific enough that the recipient cannot get it anywhere else.

---

## Archetype 3 — Cold to RevOps / SalesOps

### R1. The integration-mechanic

```
Subject: [SPECIFIC SYSTEM] → [SPECIFIC SYSTEM] sync at [COMPANY STAGE]

[REVOPS LEAD NAME] —

The [SPECIFIC FIELD] sync between [SYSTEM A] and [SYSTEM B] at [STAGE]
is the part of the stack that breaks first under [SPECIFIC GROWTH
CONDITION]. We watched it break at [COMPARABLE COMPANY] when they crossed
[SPECIFIC THRESHOLD].

The fix is [APPROACH], and we've shipped it cleanly at [N] companies.

If your stack matches that pattern, 20 minutes on what we'd do at [COMPANY]
is worth it. If not, no follow-up.

[SIGNATURE]
```

**Mechanism note.** RevOps appraises along an entirely different axis from founders or CROs — they're checking for **specificity of technical claim** before everything else. The opening must name two systems and a field. The growth-threshold reference signals you've seen the failure mode in the wild, which jumps you to the second-tier credibility filter (in-domain expert vs. generic vendor).

**Failure mode.** RevOps cuts through fluff faster than any other persona. If you can't actually defend the field-level mechanics in the first call, this template gets you to a call you'll lose. Reserve for accounts where your SE can carry the technical conversation.

---

### R2. The vendor-fatigue framing

```
Subject: Not pitching — one thing about [SYSTEM] I'd want to know

[REVOPS LEAD NAME] —

You're getting pitched daily. I am too. So I'll keep this 3 sentences.

We built [SPECIFIC PRODUCT] for the [SPECIFIC USE CASE] inside [SYSTEM].
The one thing I'd want to know if I were running RevOps at [COMPANY]:
[SPECIFIC TECHNICAL QUESTION].

If the answer is "yes that's broken," let's talk. If not, no follow-up.

[SIGNATURE]
```

**Mechanism note.** Names and inverts the recipient's mental state ("you're getting pitched daily; I am too"). This is a labeling move (Voss 2016) and a reactance-defuser (Brehm 1966) in one. The strict 3-sentence constraint signals respect for the recipient's effort budget.

**Failure mode.** The technical question must be sharp. If it's generic ("are you happy with your CRM hygiene?"), the credibility appraisal collapses immediately. Spend 20 minutes on the question per account.

---

### R3. The peer signal

```
Subject: [PEER COMPANY] just wired up [SPECIFIC WORKFLOW] — sharing the architecture

[REVOPS LEAD NAME] —

[PEER COMPANY]'s RevOps team just shipped [SPECIFIC WORKFLOW] using
[YOUR PRODUCT]. I'm sending you the architecture note because [COMPANY]'s
stack is close enough to theirs that the same wire-up would work.

The wire-up is [SHORT TIME] and the immediate gain is [SPECIFIC METRIC].

Want the note, or skip?

[SIGNATURE]
```

**Mechanism note.** Social proof scoped to **peer companies, not customer logos** (Cialdini 1984 — generic social proof underperforms specific-peer social proof). The "stack is close enough" line is the social-proof matchmaker — it claims the relevant similarity and lets the recipient verify the claim in their own head.

**Failure mode.** Requires the peer company's name to be one the recipient actually recognizes as a peer. Wrong-archetype peer signal triggers the reverse: the recipient now reads you as not understanding their segment.

---

## Archetype 4 — Cold to IC (the user, not the buyer)

### I1. The day-of-the-week opener

```
Subject: Tuesday-afternoon question on [WORKFLOW]

[IC NAME] —

Most people I send this to read it on a Tuesday afternoon, so I'll keep it
to the actual question.

How are you handling [SPECIFIC RECURRING TASK] right now? We've watched
[PEERS] solve it three different ways, and the ROI gap between the three
is roughly [SPECIFIC NUMBER].

If you want the breakdown, I can send it. If you've already solved it, I'd
like to hear how — that's the more useful conversation for me.

[SIGNATURE]
```

**Mechanism note.** ICs respond to peer-framing more than buyer-framing — they're not the budget, they're the workflow. The "I'd like to hear how" inversion (also used in F3) is again the accusation-audit-adjacent move.

**Failure mode.** ICs forward to their manager when the message reads as a buyer-targeted pitch. Keep this template strictly within IC concerns; never namedrop their manager.

---

## Universal anti-patterns

See [`anti-patterns.md`](anti-patterns.md) for the 9 outbound moves to never make and the mechanism behind why each fails.
