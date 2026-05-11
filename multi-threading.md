# Multi-threading map

> The five-role decision-architecture map for B2B accounts. The mechanism each role's appraisal pattern follows. The message frame that the appraisal pattern actually responds to.

---

## Why multi-threading is non-optional

Single-threaded deals at any seat size above $30k ACV close at less than half the rate of multi-threaded deals. The Gartner / CEB enterprise-buying research puts the average B2B decision committee at 6-10 named stakeholders for a mid-six-figure ACV. The single-stakeholder mental model — "I have a champion, they'll handle internal selling" — is wrong for any commercial deal of any size that lasts more than a 30-day cycle.

The harder version: each stakeholder on the decision committee runs their **own** appraisal cascade. Each appraisal cascade has its own threat trigger, its own credibility filter, its own effort budget. A single message frame cannot land cleanly across the committee. The AE's job in multi-threading is to develop a separate-but-coherent message for each role on the map.

---

## The five-role map

The five-role decomposition below is a working operator simplification of the Gartner buying-committee research. The roles are functional, not titular — a single named contact can occupy more than one role, and any of the roles can be unoccupied at a given account.

| Role | What they own | Appraisal they run |
| --- | --- | --- |
| **Economic buyer** | Budget authority for this specific decision | "Does this protect or grow the number I'm measured on?" |
| **Technical buyer** | Veto over how the solution integrates with existing infrastructure | "Will this break things I'm responsible for?" |
| **Champion** | Internal advocate, owns getting the deal across the finish line | "Does this make me look smart or stupid for backing it?" |
| **Blocker** | Has a structural reason to oppose the deal (incumbent vendor, conflicting initiative, personal stake) | "What do I lose if this lands?" |
| **Mobilizer** | The role most underused by AEs. Owns getting other stakeholders to the table | "Is this worth my political capital to convene?" |

---

## Role 1 — Economic buyer

**Who they are.** The person whose P&L the cost of the solution lands against, and whose performance metric the value of the solution influences. In a $250k deal at a 200-person company, this is usually a VP-level role (VP Sales, VP Finance, CRO). In a $25k deal, it might be a Director or even an IC with budget discretion.

**The appraisal.** The economic buyer runs **outcome-protection** first and **outcome-growth** second. They are not optimizing for the upside of buying; they are minimizing the downside of having bought. A bad vendor decision that costs them a quarter is a much worse career outcome than a missed-upside decision that costs them nothing visible.

**The message frame that lands.** Loss-framing scoped to a peer comparable. *"At [PEER COMPANY], the version of this that we shipped pulled [SPECIFIC METRIC] out by [SPECIFIC AMOUNT]. The version that didn't ship lost [SPECIFIC AMOUNT] to [COMPETITOR / INACTION]."* The structure is symmetric — gain on one side, loss on the other — because the economic buyer's appraisal is loss-weighted (Kahneman & Tversky 1979 prospect theory: losses are ~2x as motivating as equivalent gains).

**Anti-pattern.** Sending the economic buyer the same deck you sent the technical buyer. Economic buyers read deck pages as proxies for what they think their team thinks. Lead with the bottom-line outcome; bury the architecture diagram in an appendix they will not open.

**Multi-threading move.** Get the economic buyer's first message via the champion, not via cold outbound. Champion-mediated introductions land an order of magnitude harder than cold approaches to the economic buyer because the credibility appraisal is pre-cleared.

---

## Role 2 — Technical buyer

**Who they are.** The person who will be responsible for the integration's stability after the contract is signed. CTO, VP Engineering, Director of IT, RevOps Lead, depending on the product category.

**The appraisal.** The technical buyer runs **integration-risk** first. They are checking three things: (a) Can this be wired into our existing stack without a rewrite? (b) What does this break that we currently rely on? (c) Who is responsible at 2am when this fails?

**The message frame that lands.** Specificity at the field level. *"The integration sits between [SYSTEM A] and [SYSTEM B]; we expose [SPECIFIC API SHAPE]; failure modes are [SPECIFIC LIST]; on-call escalation runs through [SPECIFIC PATH]."* The technical buyer's credibility filter rejects anything that reads as marketing-speak in the first 30 seconds. The deck is irrelevant; the architecture document is what they read.

**Anti-pattern.** Selling the technical buyer on outcomes. They don't care about outcomes; they care about the absence of incidents. Frame in incident-language, not outcome-language.

**Multi-threading move.** The technical buyer's veto power is real and frequently fatal. Surface their concerns before the economic buyer sees the deal — a deal that the economic buyer wants but the technical buyer vetoes is much worse for the relationship than a deal that the technical buyer has already signed off on.

---

## Role 3 — Champion

**Who they are.** An internal advocate who has decided that backing the deal is in their interest. Often the buyer-side IC or manager who first surfaced the problem the solution addresses.

**The appraisal.** The champion runs **personal-stake protection.** Their question is *"will this make me look smart or stupid for having backed it?"* The champion is not optimizing for the company's outcome; they are optimizing for their own perceived judgment within the company. (This is not cynical; it is the structurally correct objective function for anyone whose career depends on the perceived quality of their decisions.)

**The message frame that lands.** Ammunition. The champion needs **specific, defensible, prepared material** they can use in internal conversations where the AE is not present. The champion's value to the deal is proportional to how much internal-selling work they do, and the AE's job is to make that internal-selling work cheap and effective.

The artifacts the champion needs:

- A one-page internal-business-case document. Single-page, headline-finding format, executive-buyer-facing.
- A "what to say to objections" cheat sheet. Three or four objections, with the response the champion can give.
- A peer-comparable case study. Same industry, same stage, same problem, same outcome.
- A specific quote from another customer that the champion can credit (with permission).

**Anti-pattern.** Treating the champion as the sale. The champion is not the buyer; they are the AE's interior agent. The sale is closed by the economic buyer with the technical buyer's sign-off, mediated by the champion's internal-selling work.

**Multi-threading move.** Identify the champion early (Phase 1 of discovery) and explicitly ask them what artifacts they need to sell the deal internally. *"What would make it easier for you to take this to [economic buyer]?"* is the highest-value 12-second question you ask in any deal.

---

## Role 4 — Blocker

**Who they are.** Someone on the committee whose interests are not served by the deal closing. Common archetypes: the incumbent-vendor's internal advocate, the person whose budget the new spend would consume, the person whose initiative the new solution would deprecate.

**The appraisal.** The blocker runs **threat-detection** continuously and is highly sensitive to attempts to bypass them. A blocker who feels bypassed will escalate to defending their position publicly, which is much harder to dislodge than a blocker whose objections were surfaced and acknowledged early.

**The message frame that lands.** Direct acknowledgment of the blocker's concern, paired with a structural mitigation. *"I know [SPECIFIC CONCERN] is real — it's the reason this deal has stalled at two other companies in your shape. The way we addressed it at [PEER] was [SPECIFIC MITIGATION]. If that maps to your concern, I'd want 20 minutes to walk through it with you."* The frame names the threat (which lowers its salience — Lieberman et al. 2007 affect-labeling research) and offers a path that does not require the blocker to back down publicly.

**Anti-pattern.** Routing around the blocker. AEs do this instinctively because routing-around feels more efficient in the short term. It is much more expensive in the medium term — the blocker, once they realize they were bypassed, becomes a vocal opponent rather than a quiet skeptic.

**Multi-threading move.** Pre-empt the blocker's objection through the accusation audit (Voss 2016). *"You're probably thinking [SPECIFIC OBJECTION]. That's the right thing to be thinking. Here's why we're not worried about it: [SPECIFIC RESPONSE]."* See [`closing/accusation-audit.md`](closing/accusation-audit.md).

---

## Role 5 — Mobilizer

**Who they are.** The role most underused by AEs and most heavily emphasized by the Gartner buying-committee research. The mobilizer is the person on the committee with the political capital to **convene** the other stakeholders — to call the meeting where the deal gets debated, to send the email that gets the economic buyer to read the deck, to commit to a decision-timeline.

The mobilizer is often **not** the buyer with the most direct stake in the problem the solution addresses. They are the person with the cross-functional credibility to drive a multi-stakeholder process.

**The appraisal.** The mobilizer runs **political-capital optimization.** Their question is *"is this worth me using my standing to convene the right people?"* Mobilizers have a limited budget of convening-actions per quarter and will spend it on whatever has the highest expected return for their own standing.

**The message frame that lands.** Position the deal as **the prudent move for a thoughtful operator**, not as a high-upside bet. Mobilizers spend political capital on deals they can defend as obviously-correct in hindsight. *"Three peer companies have moved on this in the last 90 days. The ones that didn't are now playing catch-up."* Loss-framed peer movement is the mobilizer's preferred frame because it lets them position their convening-action as keeping pace with the field rather than taking a risk.

**Anti-pattern.** Targeting the mobilizer as a buyer. They are not buying; they are convening. Selling to a mobilizer triggers their political-capital appraisal in the wrong direction (they read the deal as the AE's interest, not theirs).

**Multi-threading move.** Identify the mobilizer through the question *"who at [company] has historically driven cross-functional decisions like this?"* The answer is often not on the obvious org-chart map of stakeholders.

---

## The composite move

A well-multi-threaded deal at month 2 looks like this:

- **Champion** has the one-pager, the cheat sheet, the peer comparable, and a quote.
- **Technical buyer** has the architecture document and a 20-minute call on infrastructure compatibility complete.
- **Mobilizer** has been pinged with the peer-movement frame and committed to convening the decision meeting.
- **Blocker** has been surfaced, acknowledged, and given the mitigation path.
- **Economic buyer** has received the champion-mediated introduction, the one-pager, and the loss-framed peer comparable.

The deal closes when all five appraisals resolve favorably in the same week. The AE's job is to manage the five timelines so they converge.

---

## What the empirical literature actually says

Most of the multi-threading literature is practitioner-canonical (Adamson, Dixon, Gartner / CEB survey research) rather than RCT-based. The mechanism-evidence I'm leaning on for each role is from adjacent literatures:

- **Economic buyer loss-weighting** — Kahneman & Tversky (1979) prospect theory; meta-analyses of loss-aversion (Tom et al. 2007, Gächter et al. 2007) put the loss-coefficient at ~2.0 for monetary decisions.
- **Affect labeling of blocker concerns** — Lieberman et al. (2007) imaging study; multiple downstream replications in clinical contexts.
- **Champion ammunition / internal selling** — Adamson & Dixon (2011) survey; consistent with broader social-network influence literature (Christakis & Fowler 2009).
- **Mobilizer convening** — Gartner CEB buying-committee research, not yet RCT-replicated.

When the [Atlas](https://github.com/Moranetz/closing-evidence-atlas) completes, several of the claims in this document will be either reinforced or revised. Multi-threading itself is not in the Atlas's scope (the Atlas audits *closing-technique* effect sizes, not committee-management heuristics), but the underlying mechanism claims will sharpen as the audit completes.
