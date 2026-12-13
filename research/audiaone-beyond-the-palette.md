# AudiaOne: Four ways to make the homepage behave differently

These are concept directions for the public marketing site. They are **not new product capabilities or implementation commitments**. Use fictional sample data, retain the AudiaOne identity, and leave the production site and walkthrough endpoint untouched.

The colour studies ask, “What should it feel like?” This companion asks, “What should a visitor actually do?”

| Direction | What the visitor does | Why it is different | Best use |
|---|---|---|---|
| **The Late Delivery** | Finds the date that makes the existing conclusion unsafe. | The page opens with a specific audit decision rather than a company claim. | Flagship homepage candidate |
| **Three Auditors, One Figure** | Switches between preparer, manager and partner at the same moment in an audit. | The same evidence has three different jobs without becoming three different datasets. | Product demo below the homepage |
| **The Missing-Link Test** | Turns off one piece of support and watches the screen distinguish what still ties from what can no longer be concluded. | It earns trust by revealing a limitation rather than presenting a perfect file. | Interactive demo or QA conversation |
| **The Audit Receipt** | Opens or downloads a small, legible account of how a figure was supported and reviewed. | The proof becomes an object the visitor can keep or compare. | Follow-up after the demo |

## 1. The Late Delivery: make the first screen an audit decision

**Working headline:** “The numbers agree. The dates don’t.”

Start with two readable artefacts that are clearly marked as examples: an invoice dated **31 December 2026** and a delivery note showing dispatch on **3 January 2027**. Add one plain question: **“What would you check before signing off?”** The default view makes both dates readable without interaction.

### Storyboard

1. **See the apparent agreement.** Put **AED 250,000** beside the recorded sale. Do not put a green pass on the entire engagement.
2. **Reveal the inconsistency.** The thread connects the invoice date and dispatch date. The reason the difference matters is visible in text, not colour alone.
3. **Keep the conclusion open.** Dispatch after year-end is a cut-off indicator, not automatic proof of the revenue recognition date. Say: “Review the terms and when control transferred.”
4. **Show the record.** Display the original conclusion, the new evidence, the query raised and the ensuing review. A fictional outcome can be demonstrated only if the assumed contractual terms are made explicit.
5. **Invite the visitor to continue.** “See how this looks in a full engagement.” Only now is the walkthrough the primary action.

**Design direction:** Copper Folio. One warm sheet, dark ink, one copper line and no surrounding dashboard noise. Open below with the current broad evidence trail rather than forcing an entire site into a single exception story.

**What to test:** Within 15 seconds, can an auditor identify the issue and say what evidence or terms remain to be checked? Do not present a preferred result as a completed audit.

## 2. Three Auditors, One Figure: continuity is the product

Show a persistent revenue figure and the same reference number. Three small route tabs change what the visitor sees:

- **Preparer:** which balance and source record agree, and what is still missing.
- **Manager:** which assumption or conclusion changed and where the original evidence is.
- **Partner:** what remains open, who owns it and whether the conclusion is ready for independent review.

The thread holds the same account and file identifiers in place as the views change. No role gets a new decorative dashboard; the changed field or question is what moves.

**Design direction:** Petrol Blueprint, with copper used only for source links. A split view alternates between evidence and responsibility. The mobile view should be readable with ordinary tabs and stacked content.

**Success check:** Switch roles and still find the same evidence in one action. A visitor should understand role separation without inferring a permission or workflow not verified in the actual app.

## 3. The Missing-Link Test: show what the software cannot know

Use an explicit **“Try removing the delivery note”** control on the fictional sample. The invoice and trial-balance amount remain, but the screen separates them into distinct outcomes:

- **Amount:** agrees to the source presented.
- **Cut-off:** evidence missing, so the conclusion stays open.
- **Next step:** obtain the delivery record or record an appropriate alternative procedure.

Put the note back and the thread reconnects. The state can become **Evidence available**, never “Passed” solely because a file appears. No live evidence, accounting entries, permissions, or statuses change.

**Design direction:** Ultramarine Index. Use the visual language of a readable evidence register: names, relationships and plain status words. Reduced-motion users receive the exact same state and explanation.

**Success check:** Can visitors explain why an agreed balance and an open audit conclusion can coexist? That is more meaningful than whether they notice an animation.

## 4. The Audit Receipt: give visitors one piece of proof to keep

After completing the fictional demo, let a visitor print or save a one-page receipt with five lines:

> Reported figure → mapped account → sampled transaction → relevant support → review status.

Each line has a real purpose and a source reference. Include what is still unresolved and a clear “Illustrative demo” label. The receipt is not an opinion, a signature or a substitute for the workpaper. Keep it accessible as HTML first, with a print stylesheet so the layout survives PDF export. No email capture is needed to see it.

**Design direction:** Oxblood Editorial for the print experiment, with the homepage’s prevailing UI colour left unchanged. The proof object could also be embedded directly in the Copper Folio, rather than turning it into another full visual system.

**Success check:** A reviewer who never saw the animated homepage can reconstruct the short trail and tell which decision is still open.

## What to prototype first

**Build The Late Delivery on one screen first**, against the current “Trace every figure to its source” opening as the control. Keep the same CTA, brand assets and example downstream so the comparison tests the opening and the story, not a wholesale style change. On mobile the two dates need to be visible without sideways swiping. Motion is optional; the question, documents and answer are not.

Then reuse the same fictional case in **Three Auditors, One Figure**. Only build a second full homepage once there is some evidence visitors understand the opening better. The other two concepts can live inside the first demo if they test well.

- [Colour, font and structure research](audiaone-design-directions.md)
- [AudiaOne public reference](https://audiaone.com/)
- [GOV.UK: check answers before submission](https://design-system.service.gov.uk/patterns/check-answers/) · model for explicit review and change
- [The Pudding: lead with one story before broadening](https://pudding.cool/2024/03/teenagers/) · model for showing a specific case first
