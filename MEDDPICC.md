# MEDDPICC — annotated

> MEDDPICC is a B2B sales-qualification framework, originally MEDDIC (Dick Dunkel & Jack Napoli at PTC), later expanded to MEDDPICC. Eight letters; each is a qualification dimension a deal has to pass to be real. The annotation below names the **mechanism each letter is checking** and the **discovery question that maps to it**.

---

## The frame

Most AEs use MEDDPICC as a forecast-confidence checklist. It works better as a **diagnostic for what's missing.** Each letter you cannot fill in is a concrete next-step item — a stakeholder to map, a metric to surface, a process to clarify. The discipline is to *not skip the letters you don't know* and to instead treat each unknown letter as the most important next move.

Eight letters, three categories:

- **The buyer's structural reality** — M, E, D
- **The deal's commercial substance** — P, I
- **The deal's process and people** — C, C
- **The seller's strategic positioning** — P (paper-process, the second P in some MEDDPICC variants)

The order below is the order they typically resolve in a real deal — not the alphabetic order.

---

## M — Metrics

**The question.** What specific quantitative outcome is the buyer trying to move with this purchase, and how big does the move need to be for the buyer to consider the deal a success?

**The mechanism.** Metrics is the qualification dimension that separates real deals from interested observers. A buyer who can articulate the specific number their organization is going to track post-deployment has done the internal work to justify the deal. A buyer who cannot articulate the number is either early in their evaluation (deal is real but not yet ready) or has not actually decided to buy (deal is in a holding pattern).

The metric appraisal also tells you whether the deal is **owned** or **orphan.** Owned metrics have a named person whose performance review depends on them. Orphan metrics are abstract company-level numbers nobody is held accountable for. Orphan-metric deals close at a much lower rate.

**Discovery question.** *"If we deploy this and it works the way we both think it should, what specific number changes, and what does it change to?"*

**Common failure mode.** Accepting vague metrics ("improve productivity," "drive more revenue"). Demand specificity. *"What's the baseline number today, and what would you want it to be in [TIME WINDOW]?"*

---

## E — Economic buyer

**The question.** Who has the budget authority to approve this specific decision, and has the AE talked to them directly?

**The mechanism.** The economic buyer's approval is structurally required for any deal of meaningful size. The AE's job is to (a) identify them, (b) get to them, (c) understand their appraisal pattern, and (d) deliver the message frame that lands. See [`multi-threading.md`](multi-threading.md) for the full economic-buyer treatment.

**Discovery question.** *"Who else weighs in on a decision like this, and at what point in the process?"* Then, after the answer: *"What would make it useful for me to talk to them directly?"*

**Common failure mode.** Trusting the champion to "handle" the economic buyer. The champion is essential for internal selling but is not a replacement for AE-to-economic-buyer direct contact. Deals that close without AE-to-economic-buyer contact are at high risk of late-stage stall when the economic buyer surfaces an objection the champion was unable to anticipate.

---

## D — Decision criteria

**The question.** What are the explicit criteria the buyer has committed to using to evaluate the purchase decision?

**The mechanism.** Decision criteria turn the deal from a relationship into a process. Once criteria are explicit, the AE can architect the evaluation around the criteria where they win and proactively address the criteria where they don't. Implicit criteria mean the deal can be lost on a dimension the AE didn't know was being evaluated.

**Discovery question.** *"What does the team need to see to be confident this is the right move?"* Then follow up: *"Is that the formal list, or are there additional criteria that surface during the evaluation?"*

**Common failure mode.** Accepting the formal RFP-style criteria as the complete list. There are almost always informal criteria — vendor culture fit, prior-vendor-trauma sensitivity, internal political optics — that don't appear on the RFP. Surface them via the calibrated-question move from Phase 4 discovery.

---

## D — Decision process

**The question.** What is the explicit sequence of steps from "the buyer agrees this is worth solving" through "the contract is signed and counter-signed"?

**The mechanism.** Decision process maps the deal's timeline-pressure points. Each step in the process is a risk-point — a stakeholder review, a security review, a procurement-cycle gate, a legal-review window. Mapping the process tells the AE which risk-points to address proactively (most are addressable with prep; most are unaddressable mid-cycle).

**Discovery question.** *"Walk me through what happens between you saying 'this is the right move' and the contract being signed. What are the steps?"*

**Common failure mode.** Mistaking "we'll move quickly" for a decision process. Speed is not a process. Get the actual steps named, with the named stakeholder responsible for each.

---

## P — Paper process

**The question.** What is the procurement / legal / security process the deal has to go through, and how long does it take?

**The mechanism.** Paper process is the most-underestimated source of deal-slippage in B2B sales. AEs forecasting closes in the current quarter who have not mapped paper process slip an average of 6-8 weeks because procurement / security / legal cycles run their own clocks independent of the buyer's commercial intent.

**Discovery question.** *"Once you've decided to move forward, what does the actual procurement / legal / security path look like? How long does it typically take at [COMPANY]?"*

**Common failure mode.** Treating paper process as a post-close concern. It is a pre-close planning concern. Start the security questionnaire and the legal redlines two to three weeks before the close target, not after. The buyer expects you to know this; an AE who waits to start paper process after verbal commit signals inexperience.

---

## I — Identify pain

**The question.** What is the specific operational pain the buyer is solving, and is the pain large enough to motivate the buyer to overcome status-quo bias?

**The mechanism.** Pain is the deal's energy source. Without identifiable, articulated, owned pain, the deal does not have the motivational force to overcome the buyer's inertia. MEDDIC's I is structurally upstream of the M — a deal can have metrics but if those metrics don't sit on top of real pain, the deal won't close.

**Discovery question.** This is Phase 1 + Phase 2 of the [discovery framework](discovery/framework.md). Use the question library at [`discovery/calibrated-questions.md`](discovery/calibrated-questions.md).

**Common failure mode.** Conflating pain that the AE can identify with pain that the buyer has articulated. The AE may see clear inefficiency the buyer is not yet feeling; that does not yet qualify as identified pain. Pain has to be **buyer-articulated** for the deal to be motivated.

---

## C — Champion

**The question.** Is there a named internal advocate who has decided that backing this deal is in their interest, and what artifacts have they been given to sell internally?

**The mechanism.** See [`multi-threading.md`](multi-threading.md), Role 3. The champion is the AE's interior agent. A deal without a named champion is a deal where the AE is doing all the internal selling — which means most of the internal selling is not happening, because the AE is not in the room when most of the internal selling has to happen.

**Discovery question.** *"Who at [COMPANY] would be the loudest voice for moving on this internally?"* The answer is usually a name. Follow up: *"What would make it easier for them to make that case?"*

**Common failure mode.** Mistaking enthusiasm for championship. An enthusiastic buyer-side IC is not a champion if they don't have the internal credibility to move the decision. Test championship by asking the candidate *"would you be willing to make the case to [ECONOMIC BUYER]?"* A real champion says yes; a non-champion deflects.

---

## C — Competition

**The question.** Who else is the buyer evaluating, and what are the relative strengths and weaknesses of each alternative?

**The mechanism.** Competitive context shapes the buyer's evaluation criteria, the price they expect, and the timeline they're willing to give. An AE who doesn't know what they're competing against is making blind moves on each of those three dimensions.

**Discovery question.** *"Who else are you talking to as part of this evaluation?"* Followed by: *"What do you like about [COMPETITOR]'s approach?"* (The "what do you like" framing surfaces specific competitive strengths the AE needs to address; "what don't you like" surfaces nothing because the buyer is being polite to the competitor.)

**Common failure mode.** Trusting the buyer's answer that there is no competition. There is always competition — at minimum, the do-nothing alternative. If the buyer says there's no competition, that often means the competition is do-nothing or status-quo, both of which are difficult competitive frames. Treat "no competition" as a flag, not a green light.

---

## How to read the framework

MEDDPICC works as a **diagnostic for missing information**, not as a checklist for forecast confidence. After every meaningful call, audit which letters you can fill in and which you cannot. The letters you cannot fill in are your next-meeting agenda.

A deal where you can fill in M, E, D, D, P, I, C, C with specifics is a real deal. A deal where you can fill in three of the eight is an interested observer. A deal where you cannot fill in M or E is not yet a deal.

The framework is most useful in **deal reviews** — sitting with a sales manager or a deal partner and walking through the eight letters out loud. The places you stutter are the places you need to do more work.

---

## What MEDDPICC misses

MEDDPICC was built for enterprise B2B software in the early 2000s. It does not natively address:

- **Time-to-value pressure.** When the buyer needs the solution working in 30 days, the standard MEDDPICC cycle is too slow. Mid-market deals need a shorter-cycle variant.
- **Land-and-expand motion.** MEDDPICC qualifies a single initial deal. Expansion within an account follows a different mechanic that MEDDPICC doesn't capture cleanly.
- **PLG / self-serve crossover.** When the buyer has already used the product (PLG model) and is now buying the contract version, the I (identify pain) is upstream of the AE conversation. The AE needs to work backward from observed usage, which inverts the standard MEDDPICC sequence.

In all three cases, MEDDPICC still gives the right structural questions; the operator just applies them in a different sequence and at a different cadence.

---

## Where this fits in the playbook

The MEDDPICC frame composes with the [discovery framework](discovery/framework.md) and the [multi-threading map](multi-threading.md):

- Discovery surfaces M, E, D, D, P, I in the buyer's environment.
- Multi-threading maps E, C, and the second C (competition).
- The objection matrix at [`closing/objection-matrix.md`](closing/objection-matrix.md) handles the late-stage friction when one of the letters is shaky.

A clean deal review touches all three documents. A messy deal review reveals which document the operator skipped.
