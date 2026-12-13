# AudiaOne: Design Research Beyond the Generic SaaS Look

**13 December 2026 · Marketing homepage only · Research, not a redesign or deployment**

![Palette previews: Copper Folio, Petrol Blueprint, Oxblood Editorial and Ultramarine Index](../images/audiaone-colour-directions.png)

For interaction concepts beyond the palettes, see [Four ways to make the homepage behave differently](audiaone-beyond-the-palette.md).

## Executive decision

Develop **two genuinely different prototypes**, not four colour swaps:

1. **Copper Folio:** evolve AudiaOne’s strongest existing idea. Use this as the brand-led homepage candidate.
2. **Petrol Blueprint:** test the opposite hypothesis. Keep the thread, but make the homepage work like a live evidence viewer. Learn whether visitors understand the product faster.

Keep **Oxblood Editorial** for case studies and campaigns and **Ultramarine Index** for a documentation or technical direction. These are useful alternatives, not sections to mix into the same homepage.

The issue with the earlier concepts was not that they were insufficiently polished. A dark hero, giant serif headline and paper mockup changed the look, but they could still describe almost any product. The existing [AudiaOne homepage](https://audiaone.com/) has a more defensible story: a single revenue figure progresses through the financial statements, trial balance, ledger, transaction, evidence and review. A good redesign changes how clearly that story lands, not simply how the surface looks.

There is no universal visual test for whether a design was produced by AI. In this report, “doesn’t look like AI” means **specific to the audit work, clearly authored, restrained, and identifiable without the logo**.

## 1. What to learn from the references

| Reference | Credible design lesson | How it applies here |
|---|---|---|
| [Pentagram: Circular 19](https://www.pentagram.com/work/circular-19) | A restrained type and colour system can make a purposeful break in the grid more noticeable. | Make most evidence panels align to the same grid. Let the first thread-to-evidence crossover be the deliberate break, not every panel. |
| [Pentagram: Century exhibition](https://www.pentagram.com/work/century-100-years-of-type-and-design) | Curation lets real artefacts carry a display. The identity supports what is on show. | The artefact is an auditable record, not an ornamental stack of paper. Show account codes, a real date relationship, and a clear basis for the reviewer’s decision. Use synthetic or approved public data only. |
| [Klim: Financier for the Financial Times](https://klim.co.nz/blog/financier-design-information/) | Text and display cut serve different reading jobs. Editorial authority comes from hierarchy and repeated usage, not from salmon or serif type alone. | Keep a display face on headlines. Use the reading/interface face on explanations, controls and tables. Do not make the whole page italic or import the FT masthead look. |
| [GOV.UK: Step-by-step navigation](https://design-system.service.gov.uk/patterns/step-by-step-navigation/) | Arrange actions around the task and give steps specific names. | “Open the ledger” is clearer than a poetic chapter title. Show a readable route even when motion is disabled. |
| [IBM Carbon: Typography](https://www.carbondesignsystem.com/building-blocks/foundations/typography/overview) and [data tables](https://www.carbondesignsystem.com/building-blocks/core/components/data-table/guidelines) | A structured type scale and familiar table behaviour make a dense interface legible. | Let account, source, amount and status retain the same meaning across the sample. Don’t design six visually unrelated data widgets. |
| [The Pudding: This Is a Teenager](https://pudding.cool/2024/03/teenagers/) | One concrete subject creates a reason to care about the larger dataset. | Open with one figure and one selected transaction. Tell one consequence when a late delivery note changes the cut-off review. Do not stack abstract promises. |
| [Apple: Compare iPhone models](https://www.apple.com/iphone/compare/) | Comparison works because corresponding attributes line up. | Put the original and revised audit conclusions on the same baseline. Show the changed field, the source and the consequence side by side. |
| [Nielsen Norman Group: Layer-cake scanning](https://www.nngroup.com/articles/layer-cake-pattern-scanning/) | Descriptive headings help visitors scan for answers. | Make the headings tell the complete story on their own. Don’t require scrolling through a short film to understand the product. |

These are observations about the cited examples and deliberate adaptations, not claims that one style converts better. No performance or visitor testing was run.

## 2. Four directions with different structures

### A. Copper Folio: the bound workpaper

**Message:** “Trace every figure to its source.”  
**Visual rule:** Cream does most of the work. Copper appears when something connects, not just when a surface needs colour.

- **First screen:** Put the headline in the left column and a statement extract, rather than a fake browser window, on the right. Give the figure a source reference that the visitor can click.
- **Structure:** Statement cover → three substantial exhibits → one exception and the reviewer response → walkthrough. The six audit record types can still be visible within the exhibits, but they need not make six identically designed cards.
- **Thread job:** It starts at the amount, crosses to the mapped account and stops where there is a genuine reveal. Keep a text-based step link and static version of the route. A seam in the margin can carry orientation; avoid a line constantly crossing text.
- **Type:** Keep AudiaOne’s Instrument Serif for display, Inter for body and controls. Use right-aligned tabular amounts. Allow just one small italic emphasis in the headline, not a whole page of italic as a style shortcut.
- **Risk:** Can look like faux vintage stationery if everything has rotation, noise and stamped labels. Use texture only on the actual evidence artefact, with the main page quiet. Skip a generic glowing “AI” motif.

### B. Petrol Blueprint: the evidence viewer

**Message:** “Start with the figure. Inspect the support.”  
**Visual rule:** Near-white sage and dark petrol organise information. Copper remains the thread for brand continuity; petrol handles buttons and navigation. The displayed palette scores below are for the specified accent, not any extra copper treatment.

- **First screen:** Put a compact title above a usable evidence viewer. Show a two-column relationship immediately: source navigation to the left; the corresponding working document to the right.
- **Structure:** Persistent index on desktop → paired statement and TB evidence → selected transaction and original source → reviewer decisions and walkthrough. On phone, use an index and jump links with the records stacked. No pinned multi-screen experience is required.
- **Thread job:** It marks selection and connects the figures that reconcile. Changing the selected record should change the highlighted evidence and the explanation, not just the accent colour.
- **Type:** IBM Plex Sans for the interface and headings; Plex Mono only for account codes, file IDs, and optional trace labels. Use the Sans for amounts unless testing shows that a fixed-width type is needed.
- **Risk:** Could look like a dashboard template. Do not add KPIs, radar charts or unrelated statuses. Show a single job end-to-end, with one clearly labelled example exception.

### C. Oxblood Editorial: the audit case story

**Message:** “One delivery note changed the year-end conclusion.”  
**Visual rule:** Ink and paper dominate; wine-coloured marks identify editorial references and the changed item.

- **First screen:** Lead with a specific audit case, not a company slogan. Put a short deck under the headline and a narrow case index beside the story.
- **Structure:** Lead story → what the auditor first saw → what changed → previous and revised conclusion comparison → short explanation of how AudiaOne records that chain → CTA.
- **Thread job:** Use it as a margin annotation. An exhibit opens next to the sentence it proves, not in a generic feature card.
- **Type:** Newsreader display or text cuts where appropriate, with Source Sans 3 for navigation, captions and UI. This pairing is a proposed preview choice, not the Financial Times’ actual typography; FT commissioned the Financier families.
- **Risk:** A reader might think AudiaOne is a newsletter or an audit firm. Put “Audit software for UAE firms” and a product view in the first screen. Do not copy the FT’s colour, fonts or styling as a set. Strong candidate for a case study, weaker default homepage.

### D. Ultramarine Index: the modern archive

**Message:** “Every conclusion has a record.”  
**Visual rule:** Quiet paper, square-edged documents and an ink-blue index. The colour marks links and references; status still gets words.

- **First screen:** Use the left side as a clearly numbered catalogue and the right side as an open exhibit. One line of plain copy explains that this is audit software, with the first sample ready to inspect.
- **Structure:** Index 01–04 → split exhibit and provenance → review history → methods and disclosures → CTA. Grid lines, margins, folios and consistent labels provide the identity rather than gradients or photos.
- **Thread job:** A restrained blue index can coexist with the original copper connection, but they must mean different things: blue is navigation, copper is the evidence relationship. Put the link beside a name or rule, never signal it only through colour.
- **Type:** Source Serif 4 for chapter titles and document headings; Source Sans 3 for labels, copy and data. Test headings around 52–70 px desktop before going larger. The hierarchy should still be recognisable at 375 px.
- **Risk:** Can become sterile or look like a document portal. Put one unmistakable example of change after review early in the experience. Save for documentation or a support-led pitch if the main homepage needs warmth.

## 3. Palette tokens and contrast

Roles are explicit. Surface is for exhibits, accent is for buttons or text links where contrast holds, and dark/ink-on-dark are reserved for selected transitions. Maintain separate semantic status tokens; don’t map “exception” to the thread’s brand colour alone.

| Theme | Base | Surface | Text ink | Action / accent | Dark surface | Ink on dark |
|---|---|---|---|---|---|---|
| Copper Folio | `#F7F1E8` | `#E8DAC4` | `#3B2418` | `#8F4A1E` | `#24140C` | `#FFD2A0` |
| Petrol Blueprint | `#EDF1EA` | `#DCE6DA` | `#192E2B` | `#285F51` | `#102D2A` | `#C1E2CC` |
| Oxblood Editorial | `#F5E9E2` | `#EBD6CD` | `#2C1C21` | `#7B2E42` | `#321C24` | `#F1BEC2` |
| Ultramarine Index | `#F4F2EB` | `#E5E0D3` | `#252921` | `#2641A3` | `#17234B` | `#C4D0FF` |

Contrast below is calculated using [WCAG’s relative luminance method](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) on flat sample colours; the AA baseline for normal text is **4.5:1**. It is not an accessibility sign-off for any eventual design. For example, Copper Folio’s accent on the deeper surface has the least margin in this set, so keep that pairing solid and avoid texture under small copy.

| Theme | Ink on base | Accent on base | Accent on surface | Ink on dark | Base text on accent button |
|---|---:|---:|---:|---:|---:|
| Copper Folio | 12.88:1 | 5.91:1 | 4.82:1 | 12.69:1 | 5.91:1 |
| Petrol Blueprint | 12.52:1 | 6.46:1 | 5.75:1 | 10.50:1 | 6.46:1 |
| Oxblood Editorial | 13.62:1 | 7.63:1 | 6.50:1 | 9.71:1 | 7.63:1 |
| Ultramarine Index | 13.22:1 | 7.92:1 | 6.73:1 | 10.02:1 | 7.92:1 |

## 4. Typography that earns its place

- **Display:** One face, one job. [Instrument designed Instrument Serif for large sizes](https://github.com/Instrument/instrument-serif). Keep it away from micro-labels, buttons and dense evidence. Treat 60–82 px desktop and 44–56 px phone as a starting range for Copper, not a rule. Test the real headline rather than lorem ipsum.
- **Reading:** [Newsreader](https://github.com/productiontype/Newsreader) was designed for on-screen reading in content-rich settings. Where paragraphs matter, start with 16–18 px and roughly 1.5–1.65 line height. Test around 52–68 characters per line on wide screens instead of stretching paragraphs across the grid.
- **Controls and metadata:** [Source Sans is designed for UI](https://github.com/adobe-fonts/source-sans); [Source Serif complements it across text sizes](https://github.com/adobe-fonts/source-serif). [Carbon’s Plex type system](https://www.carbondesignsystem.com/building-blocks/foundations/typography/overview) is a precedent for keeping layout roles consistent. Start at 13–14 px for buttons/captions that matter. Limit all-caps tracking to a few short index labels; never use it on full sentences.
- **Numbers:** Test “AED 12,480,600”, “AED (94,250)” and a long ledger description. Use tabular numerals where supported, align decimal values, and keep currency labels separate where this helps alignment. Test whether column widths still work at 200% zoom.
- **Licensing and loading:** The font candidates above have open-source distributions in their official projects; use the licence bundled with the exact downloaded build and retain notices. [IBM Plex source and licence](https://github.com/IBM/plex) and [Inter’s official site](https://rsms.me/inter/) are the primary references. Don’t reuse Apple’s proprietary visual system or assume Financier is a free replacement. Start with current Inter and Instrument for Copper rather than shipping four families on one page. If Arabic becomes a requirement, choose and test an appropriate Arabic companion and right-to-left layout separately.

## 5. The specific changes that would avoid a generic result

| Generic shortcut | AudiaOne decision |
|---|---|
| Gradient behind every hero and rounded cards for every idea | Pick one main surface and one deliberate contrast change. Use a ruled exhibit where documents belong and a text passage where a panel adds nothing. |
| Heading like “The future of audit is here” | State the outcome in an auditor’s language: “Trace every figure to its source.” Put the evidence beneath it. |
| Invented dashboards, arbitrary charts and fake metrics | Use one labelled demo engagement and a coherent example that reconciles. An exception is often better proof than another green badge. |
| Thread used as an endless ornament | Give the thread an origin, a destination and a visible consequence. Pause it when it connects those positions. Make the same contents available without motion. |
| Every section uses the same two columns and spacing | Plan a rhythm: a short prompt, a larger exhibit, then a compact before/after. Consistency comes from type, margins and meaning, not repeated card shape. |
| Tiny muted text mistaken for polish | Reserve small type for optional metadata. Keep primary labels readable on an ordinary phone. Prefer visible labels over icon-only or colour-only cues. |
| Benefits with no source or decision | Show the exact action, what changed and who approves. Do not promise a reduction in audit time unless there is measured evidence. |

## 6. What to prototype and how to choose

Use the **same approved audit example, copy length and walkthrough route** for the first two variants. Test at 375 and 1440 px, 200% zoom, keyboard only, reduced motion, and a regular phone on a slower connection. Check the real logos, focus visibility, contrast, source labels and that the page is still understandable if animation never runs. Retain the existing HTML/CSS/JavaScript stack. This research does not change the live site, its motion, or the production walkthrough form.

Ask a small group of auditors or firm buyers, without telling them which version you prefer:

1. **After five seconds:** What does this product do, and who is it for?
2. **After thirty seconds:** Find the delivery note and tell me why the review reopened.
3. **After leaving the sample:** Who made the final decision, and where would you request a walkthrough?
4. **Without the logo:** What do you remember about the design?

Pick the variant that people can explain and navigate accurately, not the one with the most impressive screenshot. My recommendation going in is **Copper Folio as the homepage, with Petrol’s evidence-viewing interaction tested alongside it**.
