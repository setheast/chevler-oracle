# Chevler Oracle — Quoting Module Specification (v1 draft)

*Drafted 13 Oct 2026, distilled from the estimator sandbox (`chevler-pricing-calculator`), the
ERP v1 audit (`erp-v1-harvest-report.md`), and the October 2026 data findings (S7/S8). For Seth's
review; the open decisions are in §7. The sandbox's `docs/production-knowledge.md` remains the
production-rules source of record until its contents migrate here.*

---

## 1. Doctrine

- **Truth-first, not parity-first.** The module must NOT reproduce today's quotes. The spreadsheets
  and the sandbox's parity engines are reference oracles used to quantify and explain divergence —
  never acceptance targets. Every rate/speed/waste parameter carries a source, a date and a
  confidence level (estimate → observed → verified, per ERP v1's design), and is editable only
  through an audited Review & Save.
- **Accuracy doctrine.** Anything grouped splits into components; everything is editable; GP/NP are
  bullet-proof: quoted unit price is rounded to 2dp and every total = unit × true unit count
  (the sandbox's `quote-figures` invariants, including currency rows).
- **The assumption engine.** From minimal inputs the module proposes everything it can, each
  proposal showing its Standard + source, each deviation a visible override, with advisory checks
  (error / attention / info) that never block silently and always suggest the way forward.
  Recalled quotes and saved products re-price exactly (missing new fields = legacy behaviour).
- **Making price + delivery line (§11 decision, 11 Oct 2026).** The per-1,000 is the MAKING price
  and GP/NP are measured on it. Delivery is a separate per-job line: interim = the delivery
  option's flat % (EXW 0 etc., Incoterms + export VAT as built in the sandbox); target = real
  pallets × PlasPac tariff with an explicit delivery-margin % parameter.
- **Commercial layer per ERP v1's pricing brief** (`CC-BRIEF-pricing-structure.md`): the
  calculation order (unit cost → list price → tier discount → customer discount → contract price →
  manual adjustment → final price + net margin → approval), per-category margin floors measured net
  of discounts, and the approval ladder (Sales −2% → Director −2% → MD; below floor always top).
  The quoting module emits the *unit cost* and *making price* that feed this chain; list-price
  machinery is the pricing workstream's scope, designed-for here, not built first.

## 2. The guided flow

One wizard for every product family. Each step is a collapsible section: complete → collapses to a
one-line summary → next expands. Any collapsed step reopens for edits; edits ripple forward with
the affected steps flagged. The command bar can pre-answer steps 0–2 (it parses customer, product
code, dims, material, gsm, quantity); everything it understood is shown and editable.

| Step | Question | Auto-completion sources | Checks (examples) |
|---|---|---|---|
| **0. Who & what history** | Customer (tier, contracts, currency), or anonymous. Repeat? | **invoiced sales history (last / current price paid, volumes, frequency — ruling 67)**, saved products, quote/job history, similar-products routing history (S8) | stale-price flag on re-quote; Draft/Do-Not-Use spec status |
| **1. Product family** | Printed Sheets · Sheets · Reels · Discs/Ovals · Wraps · Cases · Liners | — (one click or parsed) | family quotable? (rates signed off) |
| **2. Size & material** | dims; grade = type + gsm + colour | material catalogue (grade→widths→dated preferred price); blank/flat-blank guides | no priced width; gsm outside machine envelope; stale price |
| **3. Tool** | needed? have one? | **die auto-fit** from the register (dims → die, either orientation); nearest dies + "what jobs ran them" when no exact; new-tool amortisation when none | tool-lane-width; tool drift vs register; heads vs machine class |
| **4. Machine / route** | which machine(s) | tool→machine compatibility; for printed work **route candidacy** (every capable machine priced, cheapest recommended, override recorded — ERP v1 gap #1, kept); multi-machine running standards | speed vs quoting bands (rated warns); printed-never-Slitter; machine can't take gsm/width |
| **5. Piece & conversion** | web/sheet, piece, lanes, QPA, trim, conversion | per-lane from die web ÷ heads; slit rule; QPA = blank ÷ reel m / sheet fit; press-time conversion (S6) with per-job speed override; die's feed waste | QPA vs rule; wasteful cut; reel-in-mm; util colours |
| **6. Quantities & margins** | breaks, target NP, show-in-pricing | customer's usual quantities; MOQ from reel maths | margin floor; order weight & logistics (pallets when tariff lands) |
| **7. Delivery** | option (Incoterm), destination, currency | customer default; export → VAT zero-rated; live ECB FX (48h validity) | UK-option-abroad contradiction; unrecognised destination; carriage override conflict |
| **8. Outputs** | customer quote + internal blueprint + **S&R** | — | checks-at-issue recorded on the quote |

**Structure & Routing (S&R)** is generated with the quote: the product structure (materials with
QPA/waste) and the ordered routing (machines, tools, speeds, setup, crew) exactly as priced — the
document production runs to when the quote becomes a job. It is a projection of the engine's
internals, not a separate entry.

**Internal blueprint** (from the sandbox, kept whole): every input as entered with overrides
flagged, every rate from the snapshot, the customer quote as issued reproduced verbatim, order
weights, checks at issue, the legacy-comparison table while families bed in, and a reproduction
check proving the stored snapshot re-prices to the quoted figures.

**Ported from ERP v1's frontend**: RouteComparisonPanel (per-route columns, cheapest-per-qty
highlighting, confidence badges, recorded override), spec summary chips, utilisation colours.
**New**: the stepper shell, the delivery/VAT/currency step, the outputs step, the command bar.
**Retired**: machine parameters on the Cases configure screen (the engine + register supply them).

**Post-founding rulings (13 Oct 2026, decided and shipped in the live sandbox — binding here):**

1. **A saved product is the SPEC only.** Quantities, margins and pricing are never stored on a
   product — they belong to the quote (recalled from a saved quote). The product code is OPTIONAL
   at save time (often unknown yet; blank codes never collide; the name stands in until the code
   exists). Step 0's recall and step 6's prefills follow this split: spec from the product,
   commercials from the customer's quote/job history.
2. **The assumption engine proposes what we BUY TODAY, not what history ran.** Mill ("mother")
   reels carry stock-file liveness (live / dormant / obsolete): the sandbox panel reads "from
   1040mm mother (now obsolete — live is 1065mm)" and its Use button targets the LIVE reel; the
   blank guide confirms the mother against the selected grade's live mill reel (Singleproof 90 →
   the 1065mm FSC line). Oracle's Materials plane therefore needs per-stock liveness, and step 2
   confirms the mother from the grade, not from a default.
3. **The historic BOM + routing joins are step 5's autocompletion goldmine** (sandbox
   production-knowledge §14): TblBOM gives each product's real material (type/colour/gsm, slit
   width, reel length), its QPA in the estimator's own convention, and — one BOM level up — the
   mother reel plus the slitting/sheeting waste (2.5% reels / 5% sheets); TblShopOrdHistory gives
   last-order recency; TblRouting's run factor is output/hr in 1,000s with actual cycles/min =
   output ÷ 60 ÷ nest (the DB's own TblRoutingsCycleCheck relationship). All extracted and shipped
   (`similar-products.json`, regenerable by script).
4. **Oblong Reel Fed blank rule, evidenced from 65 historic BOMs**: blank along the web =
   D2 + 2·D3 + 6–8mm trim (the QPA driver); ~~the slit WIDTH is die-specific (D1 + 2·D3 plus
   10–32mm) — the die or a matched historic product supplies the width~~ **[width superseded
   14 Oct — ruling 10 below: it comes from the mother reel]**, the formula supplies the
   QPA, and the width never changes the QPA. (R13 tracks Stuart's confirmation.)
5. **Both estimator forms gained a "Clear all"** (fresh-start remount) — carry the affordance into
   the stepper shell.

**Post-founding rulings (14 Oct 2026, decided and shipped in the live sandbox — binding here).**
Full write-up with sources, code to port and open items: `docs/sandbox-handovers/2026-10-14.md`
(copy of the sandbox's `docs/oracle-handover-2026-10-14.md`); production detail in the sandbox's
`docs/production-knowledge.md` §§15–16.

6. **The Access record is the product master.** Any of the 6,659 Access products is searchable and
   loads into the quote as a **Draft** with every assumption shown as a note (sandbox: 2,015 of
   2,026 cases/wraps load; 1,665 fully pre-filled). Paper resolves by stock code → its mill-reel
   (BOM parent) code → a type/colour name table — the table and the template rules are ADMIN DATA
   here, not code. Step 0 searches products AND the Access master; Products gain an import-as-Draft
   path. Sheets/discs/liners/reels were not yet mapped in the sandbox (wider material gap).
7. **The pallet build lives on the outer CARTON, not the product.** `TblProductCode`'s Units/Layer ×
   Layers is a legacy pair (~140 products); the real build is the carton's `TblMaterials` UK/EU
   Units/Layer × Layers, reached through the BOM (3,203 products). **Carton is an entity** (code,
   outer code, flute, colour, W×L×D, UK + EU builds); products link to it. Pallets per job =
   packs ÷ packs per pallet — the input R10's per-job delivery needs.
8. **A product is not tied to a route.** WBIG03 ran VP-16 from cut sheets but is ~30% cheaper on
   6REEL from a slit reel at a realistic speed. The sandbox moves a job between route templates by
   hand (`route-move.ts`: machine → route, the product-vs-route split of inputs) and records both
   routes' prices on the quote. Here this is native: every capable route priced and compared
   (§3 "candidate routes" + v1's RouteComparisonPanel), cheapest recommended, override recorded.
9. **Multi-head reel-fed dies cut STAGGERED (Stuart).** One slit reel feeds every head: piece width
   = the die's web (YF855: 263mm for a 133mm blank on 2 heads) and **QPA = blank ÷ heads ÷ reel
   metres**. The earlier per-lane reading (web ÷ heads, QPA ÷ reel only) gave the same weight but
   half the MOQ and not the reel actually bought. §3's material line follows this.
10. **Oblong slit width comes from the MOTHER reel**, like round cases: lanes = floor(mother ÷
    (D1 + 2·D3 + 10mm minimum spare)); width = floor(mother ÷ lanes). 49 of 61 oblong reel-fed
    products match to 1mm (86% of their orders); the minimum spare is a parameter. (R13.)
11. **8RF is dismantled — everything runs on 10RF at the same costs (Stuart).** Retire 8REEL as a
    work centre; migrate its dies, routings and order notes to 10REEL (R16).
12. **Speeds from Access are unverified** (Seth: "the default machine speeds are all wrong"): the
    WBIG03 6-7REEL die was recorded at 4/min (copied from its VP-16 die; now 12 on live). Every
    imported speed carries a confidence level and starts unverified (R14). Speed decides route
    choice (WBIG03: +11% at 4/min, −30% at 12/min).
13. **Products carry production notes** (`orderNotes`, 2,638 products — e.g. "MUST ONLY RUN ON 8RF",
    machine set-ups like "Speed 9, Heaters 4-4, Plunger 5"): typed (spec / set-up / customer) and
    shown on quotes, jobs and works orders.
14. **The internal quote lists every field and guide in screen order** (blank & reel guide, QPA
    working, speed steer, standard vs used, die, tooling/origination workings, layout cards,
    cheaper configurations, quote-time snapshots of advisory panels, the route move, a catch-all
    so no stored input is dropped). Here the form layout and the record layout should come from
    ONE definition so they cannot drift (the sandbox keeps them in step by hand:
    `quote-workings-screen.ts`).

**Post-founding rulings (15 Oct 2026 — Lewys, finance; binding here).** Write-up:
`docs/sandbox-handovers/2026-10-15.md`; detail in the sandbox's `production-knowledge.md` §17.

15. **Base labour is £20.29/hr** (fully loaded grade 3, with Lewys's headroom), not S7's £19.33;
    other grades (£25.69, £23.91) still to confirm.
16. **CHEVS crew includes a shared packer** (one per three Chevlers) — the ×(2÷1.5) is real crew,
    so Oracle's explicit crew for a CHEVS station must include it.
17. **One efficiency per machine, from the productivity reports / timesheets** (10RF ≈ 93%) —
    the single productivity factor replaces the model's 85% and the quotes' 75%.
18. **S&A stays 15.5%; its recovery method is open** — machine-hour rates (Lewys) vs a fixed
    per-order charge + small value-linked % (Seth). Both agree a flat % overcharges big jobs.
19. **Delivery line = PlasPac rate cards (pallets × zone) + ~15% margin**; the 4.5% pot also
    holds storage, dispatch, rebates and charged shipments, which need a home when it retires.
20. **A bad-debt allowance of £50k/year** is a named parameter (sandbox: 0.82% of price = £50k ÷ £6.1M forecast sales),
    deducted in NP, excluded from legacy baselines.
21. **Every pricing change is watched against a frozen legacy baseline** — the per-quote drift
    view (sandbox "Compare with workbook price") carries into parallel running (§6).

**Post-founding rulings (16–26 Oct 2026 — Seth, Lewys, James, Stuart's S9 list; binding here).**
Write-up: `docs/sandbox-handovers/2026-10-26.md`; detail in the sandbox's `production-knowledge.md`
§19–§21.

22. **Engineering is inside the machine-hour rate — no engineer premium anywhere** (Lewys): make-ready
    is costed at the machine's own rate. The workbook's machine + £29.50 engineer make-ready is
    superseded (R17).
23. **Crew by head count**: twin head = ONE packer, three heads = TWO (3-head running is normally
    counter-productive). 9REEL is a triple head (2 operators); 10/11REEL are twin-head Snyders.
    Machines carry heads + crew explicitly; crew follows the head configuration fitted.
24. **No finance on any reel-fed machine; depreciation belongs in the rate.** Only the flow wrapper
    carries finance.
25. **Machine rates are a CALCULATION, not typed numbers**: budget line × recovery share (per-machine
    drivers — m², running hours, kWh, crew, history split) ÷ running hours + crew × base labour, held
    in the calibration module from Lewys's budget table (R18). Each recovery basis is an explicit,
    owned choice (several are historical: general hands on reel formers only, depreciation on space,
    "history" splits, site expenses on unmeasured waste tonnage).
26. **Idle capacity is a pricing-policy question, not a rate**: 11REEL (idle since its customer was
    lost) shows full absorption overpricing exactly the work one would load onto spare capacity.
    Decide with Lewys how quotes price onto an idle machine.
27. **Historical machines** (VP-16 decommissioned; 8RF dismantled) keep their rates for re-pricing
    old quotes but are never routable; quotes on them raise an advisory check.
28. **Tools carry a data-confidence level; reference tools prove existence only.** A die known only
    from a low-confidence list (Stuart's 2013 crimped-case catalogue, 491 sizes) is searchable but can
    never be fitted or drive a routing until enriched (fits-machines, heads, cycles). A blank
    fits-machines must never mean "fits any" for such a tool.
29. **Resilience**: daily backups and continued access if the internet goes down are requirements
    (today's on-premises server provides both). One estimator, one source of truth replacing Access
    + Excel + the three calculators.

**Post-founding rulings (27 Oct 2026 — Hannah, Operations Manager, via Seth; binding here).**
Write-up: `docs/sandbox-handovers/2026-10-27.md`; detail in the sandbox's `production-knowledge.md` §22.

30. **The whole mother reel consumed is costed, and it decides the reel-fed route.**
    - **The case (Hannah):** 51 × 38 round cases in GP Kraft 50 go on RF2 (single head), not 10RF (twin head). Kraft comes only as a 960mm mother reel; 10RF's 263mm web cuts 3 from it, leaving 171mm (17.8%) offcut. The 1–5REEL die cuts 7 × 137mm lanes (0.1%).
    - **The rule:** route costing charges material + ink + conversion on the offcut too, because the full mother runs through the press/slitter. Otherwise twin-head routes look cheaper than they are on a reel that doesn't divide.
    - On white GP the 1050 reel slits 4 × 263 cleanly, so the same product is right on 10RF.
31. **Slitting tolerance is a calibration parameter.** Lanes = floor((mother + tolerance) ÷ slit width), with the tolerance seeded at 3mm from Access: 132 of 1,161 reel products are slit 1–3mm over nominal, and the median offcut is 0%. Offcut above a flag share (seeded 5%) triggers a search for a cleaner-slitting die on a running former (R19).
32. **A quote's material is a stock line (Materials row), never a name + gsm key.**
    - The line fixes the price (the workbooks priced the first VLOOKUP match) and, for a mill reel, the mother reel width that drives slitting.
    - Labels say what the line is: `102404 63gsm Black Market Paper (1,200 Mill Reel)`, `(525 × 750 Sheet)`, `(285 × 4,000m Slit Reel)`.
33. **A multi-head die's web width is measured, never derived.** Without it the die can't be compared on mother-reel waste (the 51×38 10REEL 2-up die's 263mm is known only from product BOMs) — R7.
34. **Packing (nest / sleeve / pack / outer) belongs to the product + route, not the size.**
    - 51×38 50gsm GP: twin-head reel formers pack 20 / 660 / 19,800 (91% of 157m units sold in 2 years); the single-head ones have no standard.
    - Across all round cases the leading nest differs by machine in 35 of 44 multi-machine combinations; paper colour doesn't matter, grade + gsm do.
    - A new product's packing is a suggestion with a certainty: recorded standards first, then history by size + grade/gsm + machine group.
35. **Packing Standards are master data with source + confidence:** who said it, when, Confirmed (beats history, 100%) or Provisional (with its own certainty %) — doctrine 1 applied to packing (R21).
36. **Every proposed Standard shows how sure it is.** A % only where it's computed from frequency; otherwise a level — Confirmed (named ruling / measurement), Evidenced (our data, unconfirmed), Assumed (default). Never a made-up %. Displayed in the flow and printed on the blueprint (doctrine 3).
37. **The print press is a costed route decision** (Stuart, S11).
    - Narrow Reeler + stereo (~£250/colour, one per colour) vs Wide Reeler + cylinder (~£1,250/colour); a solid print needs a cylinder.
    - Narrow max 526mm, 516 stocked; a wider mother is slit to equal pieces first (a charged Slitter pass); stereo lanes are equal.
    - Choose the cheapest all-in, origination included, at the quoted quantities (51×38 kraft: narrow to ~700k–1m).
    - Press time is costed on the press WEB. Origination is a per-press, per-colour item with an "already held" state per design → a Print Tools register (seed: Access `TblPrintTools`).
38. **Every conversion pass is costed on time × rate, never a flat £/kg** — flat rates mis-rank routes (the Slitter's £0.41/kg is ~10× its press-time cost; R22).
39. **Seth's operating model:**
    - The user enters size, material, print, quantity; the system decides former, press, layout, packing and origination as Stuart does, recording each decision with its certainty on the blueprint.
    - The detailed fields live in an **Admin mode**.
    - **Production rules are admin-maintained, audited parameters**, so knowledge from production conversations is entered without a release (Packing Standards are the first).
40. **The system chooses the route — machine × press × layout.**
    - Every running former with a ready die for the size is combined with each press/layout, priced all-in at every quantity through the one engine. The cheapest at the most quantities is applied; every alternative is recorded with its price or the reason it was excluded.
    - Sandbox: Reel Fed (2RF vs 10RF; 51×38 kraft → a single-head former on the narrow reeler).
41. **Confirmed beats evidenced for Standards.** A confirmed production rule (Stuart's speed band) overrides unverified imported data (an Access die's rated speed) when that data is higher, and both are shown. An unmeasured twin-head die web is evidenced from product history until measured.
42. **A blank input never prices as free.** Required inputs are enforced before pricing (a blank nest priced the machine at £0 in the sandbox), and a zero-cost machine is an error.
**Post-founding rulings (28 Oct 2026 — Seth; binding here).** Write-up: `docs/sandbox-handovers/2026-10-28.md`; sandbox `production-knowledge.md` §26.

43. **Print plates by press:** Reel-Sheet and the Narrow Reeler take a stereo or a cylinder; the Wide Reeler a cylinder only. A solid print needs a cylinder (stereo joint line) on any press that takes one, which refines ruling 37. Origination is priced per press × plate × colour; the Print Tools register holds plate type per press, and each job records the plate chosen.
44. **An un-costed option is never compared as free:** a route whose plate (or any input to its cost) has no price is excluded from the comparison, with the reason, until the price is set.
45. **Litho plates:** the Litho Printer takes a plate, £50 per colour (Seth, 28 Oct 2026). Print Tools plate types are stereo / cylinder / plate. Reconcile with the Ecoluxe calculator's existing origination charge before porting litho (R24).
46. **A printed white job uses GP Opaque** (Stuart, 28 Oct 2026; sandbox §27). A material rule — print type × colour → material grade — applied by the assumption engine when the paper is chosen and shown with its certainty. Plain white GP is still bought for unprinted work.
47. **Pack quantities on a customer quote only when certain:** from a Confirmed packing standard or the product record (a job run before, or the same packing as something the customer already buys). Suggestions stay internal; an estimate is given on request.
48. **Speed bands have a small-blank end:** speed standards are per machine group × blank band, maintained by production (a 31 × 23, 83mm blank, runs ~60–70/min against the 55 band for blanks to 100mm). R14/R8 still apply.
   - *Sandbox build (28 Oct 2026):* rulings 46–48 are built in the sandbox. The paper swap is automatic with an undo and is recorded per quote. The packing bar is a setting (seed 90%); 100% comes from packing as run on a product, a Confirmed standard or the estimator's confirmation with a note, and the decision is stored on the quote. Each speed band carries a status: a provisional band (to 85mm → 60) is Evidenced, and only confirmed ceilings block. "Customer already buys this packing" should come from customer-linked product history in Oracle, not a tick.
49. **The route optimiser tries every reel of the paper, and a reel at the die's width runs as bought** (Seth, 28 Oct 2026; sandbox §28 — YF944 runs 9REEL off a 285mm reel bought at width, no slitting). A plain reel-fed routing is chosen across every stocked reel of the grade + weight (slit, or no slitting operation at all when the purchased width is the die's web ± 3mm). The recommendation is never dearer than the routing already on the job. A single-head reel may exceed the blank by at most 20% (provisional, Stuart to confirm).
50. **A plain job never goes through a print press** (Seth, 28 Oct 2026; sandbox §29): plain wraps are reel → sheeter → guillotine → former, plain reels go through the slitter. The conversion step follows the print, not the product family's default routing.
51. **Delivery is its own quote line; 3PL storage and handling are inside the making price** (Seth + Lewys, 29 Oct 2026; sandbox §30 and hand-over 2026-10-29).
    - The per-1,000 is the making price: the old 4.5% carriage is out, and 3PL storage (pallet spaces × weeks × rate), RH&D (once per pallet, in and out) and picking (boxes broken out for split deliveries) are in, for collected jobs too.
    - The delivery line = the job's pallets × the dated 3PL rate for the postcode zone and service + the delivery margin (15%).
    - Rates (delivery cards, handling) carry effective dates. A changeover switch, Current (the %) / New (the line), shows both.
    - The rest of the old 4.5% (rebates, customs, consumables) needs its own home.
    - Every actual delivery must be recorded against its job.

**Post-founding rulings (3–4 Nov 2026 — Seth, Stuart's last call, Gaynor Morgan; binding here).** Write-up: `docs/sandbox-handovers/2026-11-04.md`; sandbox `production-knowledge.md` §31–§34. **From 4 Nov Stuart is no longer asked estimating questions:** Seth + Lewys decide; shop-floor facts come from the area owner (Hannah — operations; Lewys — finance; Gaynor Morgan — punching; Tim Bishop — dies/tooling; Sharon — sales policy).

52. **Sheet-fed round cases: flat blank = base + 2 × wall** (D1 + 2·D2); punched blanks sit in a square grid or staggered rows — the die decides (evidenced: 172 of 257 Access sheet-fed round cases).
53. **Round blanks are punched one per stroke** with a ring cutter through up to 500 sheets, placed blank by blank in staggered rows; 2-up is self-defeating on today's presses; cutting boards only where a crease is needed (20–30 sheets).
54. **Blank gap between blanks and at the sheet edges:** standard 10mm, minimum 6mm (operators); a punch work-centre setting. Layouts between the two are "tight" — shown, never auto-applied.
55. **Punch presses** (Gaynor, 4 Nov): travel head 610 × 1,000, 500 per cut; clickers 500 × 900, 500 or 334 per cut. **Each machine carries its own bespoke fields**, and a work centre can hold several physical machines (planning must know which job runs on which).
56. **Reel-Sheet** 275–526mm wide, cuts only at its cylinder repeats (197–489mm), so a printed sheet from a wider mother is pre-slit and the slitting costed; the **Sheeter** (500–1,325) slits inline on plain jobs.
57. **CHEVS crew uplift is labour only:** machine £20.94 + 2 × £20.29 = £61.52/hr (supersedes R9's whole-rate ×2/1.5). A shared packer lowers the crew only when one packer serves more than one Chev — a crew/planning-model fact.
58. **Conversion follows the operation chosen** (Sheeter £0.26/kg plain, Reel-Sheet £1.33/kg printed), never a template's flat £/kg.
59. **Every process is costed from its real steps** — e.g. punching: lifts (≤ 500 sheets), blanks per sheet, strokes = lifts × blanks per sheet, minutes per stroke, lift handling, set-up, gaps, edge margin, max sheet, head type (not a flat run factor).
60. **Amortised tooling and print origination are charged at cost** — no NP, S&A, carriage, bad debt or uplift; margins worked on the price less them.
61. **Packing on the customer quote is a per-job switch** overriding the certainty bar (ruling 47), recorded on the quote.
62. **A sheet size chosen for a printed job fills its print origination** (press, plate, colours known from the route).
63. **Proven before price:** a machine with a proven running record — the product's own history (Confirmed), else the same size + paper weight (Evidenced), last ordered within 3 years; 8REEL counts as 10REEL, VP-16 never — is recommended over a cheaper unproven machine; the cheaper route stays visible with the cost of staying proven. Selection only, never a price change.
64. **Currency while pricing:** pricing viewable in £ / $ / € at the exact rate the quote will snapshot; GBP the price of record. Forward contracts priced in € (Woodland, delivery Jul 2027) need a price-hold and currency-of-record policy (R29).
65. **Trunking from the factory to the 3PL is a cost of the goods** that the delivery-line model must carry (per pallet, in the fulfilment cost) — not yet costed (R26).
66. **3PL dwell is per job / product type, not one default** — forward-dated contract stock can sit months (R27).
67. **Invoiced sales history is reference data, and the Sales Explorer is a required view** (Seth, 4 Nov 2026 — "golden for day to day referencing"; hand-over addendum). A **Sales History plane** holds the Sage invoice lines since Jan 2019 (customer, product, date, qty, packs, units, net £, currency, credits netted; read-only, sourced and dated; curated attributes such as customer type are Oracle-owned and audited). **Quote step 0 shows the customer's last / current price paid, volumes and frequency** for the product or similar ones as a reference beside the new quote. The **Sales Explorer** (views: Explorer, Watchlist, Customer types, Budget, Quote helper; by customer / product / category / product details / machine / country / customer type; £ net, packs, units; FY Dec–Nov) becomes a reporting view over the spine. **Until Oracle is live, Seth refreshes it by uploading Excel, Access exports and Sage data**, so Oracle needs an import pipeline: source + period + date + uploader recorded, validated before applying, idempotent (replace by period or merge by invoice number), a what-changed view and rollback; sales data access controlled server-side (R30).
   - *Status (3 Nov):* ERP v1 is unchanged since the 22 Sep snapshot, so the harvest report's re-verification is satisfied. Structure & Routing gaps found in the sandbox (become Oracle engine/data requirements): conversion as a routed step with hours, production sequence, explicit crew, packaging components with stock codes, make-ready spoilage, Main's families.
   - *Deferred to Oracle (Seth, 4 Nov):* a quote-comparison tool — re-price a legacy workbook quote, then walk one field at a time to Oracle's price, landing to 4dp (first case: the 64 × 51 round case).
68. **The command bar also answers plain-English questions** (Seth, 6 Nov 2026 — e.g. "What was Cherry Tree's last order?", "Produce a quote for Speedibake", "Quote EW500 500k"). Two layers. **Layer 1 (structured, offline-capable):** codes, sizes, quote numbers, customer names and quantities (`51x38`, `EW500`, `EW500 500k`, `CHV-2610-0106`) parse without AI and open a **product card** — spec and status, die and the machine it ran on, last orders and prices paid (ruling 67), open quotes — with actions: Start quote, Re-quote at the parsed quantity, Open last quote, Find job (jobs from stage 2; until then the order history). **Layer 2 (plain English):** Claude is given Oracle's own read-only lookups as tools (last order by customer, price history, quotes by product or customer, job status) and chooses which to call; **every figure in an answer comes from a lookup result and links to its record — the model never supplies a number.** Fuzzy customer matching against the customer master ("Speedibake", "Cherry trees"); actions only ever OPEN a pre-filled wizard ("Produce a quote for X" = customer filled + their usual products and last prices to pick from) — nothing is issued, saved or changed without the user. Sales data visibility is enforced server-side per user (ruling 67); every question and the lookups it made are logged. Acceptance: a test set of ~50 real questions written by Seth, run on every change. Layer 2 needs the internet; when it is down the bar falls back to layer 1 and says so.
69. **Oracle stays usable when the internet is down, losing no more than 2 hours of work — less where possible** (Seth, 6 Nov 2026; first raised 26 Oct as "daily backups, works offline"). Requirements, whatever the hosting choice (§7 item 7): (a) **staff on site keep working with no internet** — quoting, products, jobs, planning and printing PDFs run against a server on the factory network (on-premises or a hybrid with an on-site node), not only a cloud host; (b) **recovery point ≤ 2 hours, target minutes** — continuous database replication (e.g. Postgres streaming replication / WAL archiving) to a second location, plus nightly full backups kept off site and restore-tested on a schedule; (c) **graceful degradation** of internet-only features — plain-English questions fall back to layer 1 (ruling 68), live FX uses the last cached ECB rate with its age shown (the 48-hour validity rule still applies), outbound email / Sage sync / off-site replication queue and catch up when the line returns, nothing is lost; (d) a written, rehearsed restore procedure with the recovery time stated.
70. **Zhens are planned machine by machine** (Seth, 6 Nov 2026 — to confirm on the shop floor, R31). About **15 physical Zhens**, essentially identical in their stats, but production runs many different jobs across them at once, so **each Zhen is its own machine record under its work centre** (ruling 55) and planning assigns jobs to a specific Zhen. Seth's understanding, unconfirmed: SP = standard pot, TP = twist pot; **twist-pot wraps separate better on automatic de-nesting bakery lines**, so "twist pot required" is a product attribute that limits which Zhens a job can run on. The quoting crew ratio is **one operator per 4–5 Zhens**: today quoted at 5 (labour £20.29 ÷ 5 = £4.10/hr per Zhen; at 4 it is £5.07 and the Zhen rate rises from £9.99 to £10.96/hr, +9.7%); Lewys notes the real average running is 3–4. The ratio is a work-centre standard in calibration with a per-quote Standard + Override (doctrine 3), unless Seth rules it fixed.

**Post-founding rulings (9–10 Nov 2026 — Lewys, Sharon, David Watkins (PlasPac), Seth; binding here).** Write-up: `docs/sandbox-handovers/2026-11-10.md`; sandbox `production-knowledge.md` §35–§38.

71. **A running Chev is 1.5 operators:** CHEVS = S7 machine £20.94 (confirmed) + 1.5 × £20.29 = **£51.37/hr**, no crew uplift (Lewys, 9 Nov 2026 — his latest direct answer). **Supersedes ruling 57** (£61.52 at 2 operators) and R9.
72. **The Slitter (£0.41/kg) and Reel-Sheet (£1.33/kg) rates stand until Lewys rebuilds the cost model after the consultation** (9 Nov) — calibration values, flagged, not truths (R22).
73. **Quotes default to 48 hours at the 3PL** (Sharon, Sales Manager, 9 Nov 2026): most products are called off within 48 hours; stock products sit 4–6 weeks but are priced from the price list. Default dwell 0.2857 weeks; ruling 66 stands (per job — forward-dated stock types its own).
74. **3PL storage is billed per week started** (David Watkins, PlasPac, 9 Nov 2026: "any time during the week … the full weekly rate"): billed weeks = dwell rounded up, at least one — a 48-hour stay pays a full week. The fulfilment model carries a storage-billing basis (week started vs pro rata).
75. **Trunking factory → 3PL = £150 per collection** (a full artic, David Watkins, 9 Nov 2026), charged per pallet space in the fulfilment cost: ~~÷ 26 pallets (assumed full single-stacked 13.6m trailer, R33) = £5.77 a pallet~~ *(superseded 10 Nov by ruling 92: ÷ the measured average load, 19 = £7.89)*. Settles ruling 65's "not yet costed" (R26 resolved). Per pallet space on a quoted job: £1.50 storage + £2.50 RH&D + £5.77 trunking = £9.77.
76. **The route step shows what each machine has actually run of this size** (Seth, 9 Nov 2026): per machine, the same-size products of the last 3 years at any paper weight — orders, weights, last order, the speed run (strokes/min ÷ die heads) — and, when nothing is proven, why. Routes are listed cheapest first with output/hr, £/hr, offcut, set-up per order, the factory-cost split and the difference from the recommendation; the similar-products reference is ranked best fit (size, then paper weight), then **most recent order**.
77. **Paper weights within 1gsm are the same weight — 39 = 40** (Seth, 10 Nov 2026; a 64 × 38 40gsm GP job missed the 39gsm products that proved 1REEL and took a 2017 PK product's packing). A named, audited tolerance (`SAME_PAPER_WEIGHT_GSM` = 1) on every "same paper" match: proven machine (ruling 63), run history, similar ranking, packing suggestions and recorded packing standards (an exact-weight standard beats a ±1 one). Evidence names the other weights used.
78. **The pallet build is suggested from history with a certainty** (Seth, 10 Nov 2026). Units per carton × cartons per pallet follows the carton (size, paper weight, pack — not the forming machine): same size + grade + weight → any paper of the weight → any weight (× 0.6), each first among products that packed this job's pack per carton; units per carton = the pack where it agrees with the carton's BOM rate within 2%. Orders × recency; certainty = share × n ÷ (n + 10). A pack the size never used → its usual build at half weight, offered, never auto-filled. Fresh jobs auto-fill at the packing bars; typed and as-run builds are never replaced. (64 × 38 40gsm GP → 10,000 × 30 in a C6A, 90%.)
79. **Every defaulted field carries its provenance, shown where it is entered** (Seth, 10 Nov 2026: "a small notes section that explains where the data has come from"): source (as run on product / recorded standard / history N% / typed), certainty and evidence, in plain English beside the inputs (sandbox: "Where these figures came from" in Customer Requirements) and printed on the blueprint.
   - *Open (10 Nov):* round-case slit width (R32 — 3mm minimum spare proposed, undecided); a general speed band must never read as a recommendation above a die's proven speed (64 × 38: band 36 vs rated and run 20 — R14).
80. **Cycle speeds come from what has actually run** (Seth, 10 Nov 2026 — "Stuart's banding is failing us"; sandbox §39). Per forming machine (every template): the product's own routing → same size + machine + paper weight (±1gsm, ruling 77) → same size + machine any weight (× 0.75) → same size on the machine's group (× 0.5) → sizes within 15% on the machine, a guesstimate (× 0.4); the last 3 years' products where there are any; order-weighted median; certainty = share within 10% × n ÷ (n + 10) × tier factor. **≥ 70% becomes the Standard**, 35–70% is offered; no history → the die's / machine's speed, unverified (R14). Faster than anything the size has run on that machine = attention, never an error. Routing speeds are the set-up standard each product ran at and measured efficiency is attainment against them — one basis. **Supersedes Stuart's RF speed bands and the "can't beat gravity" error**; a general band, if ever kept, must never read as a recommendation above proven runs.
81. **Quote PDF file names** (Seth, 10 Nov 2026): `DDMMYY-<quote sequence no, e.g. 0156>-Customer|Internal-<customer short name: Ltd/PLC/The/&… dropped; one word whole up to 10 letters, else first 4 letters of the first two words — Barking Bakery → BarkBake>-<qtys e.g. 30k-50k-100k>-<D1xD2xD3>-<gsm>gsm-<material initials e.g. NGP>-<print type>.pdf` — UK date of issue; k / m quantities (reels by count); initials one letter a word, a "…proof" word = letter + P, capitals kept; missing parts left out; the served Save name, the links and the emailed attachment all use it (sandbox `quote-links.ts`).
82. **Internal quote PDFs are permission-controlled** (Seth, 10 Nov 2026): the internal PDF (costs, rates, GP / NP, workings) is never for customers. Viewing / downloading it is its own permission — users without it never see the link, the server refuses the file, downloads are logged. Where it is shown, it carries an "IMPORTANT — DO NOT SEND TO CUSTOMER" confirm (sandbox `InternalPdfLink`). Customer PDFs too are private by default (ruling 83).
83. **Quotes are private: only logged-in users can open quote PDFs** (Seth, 10 Nov 2026 — "lock it down … until then, only logged in users can access quotes"; the sandbox did it the same day). Customers receive the PDF as an email attachment. **Offer sharing capabilities as and when required** — e.g. an expiring, revocable, logged customer link or a customer portal — only when Seth asks; internal PDFs stay under ruling 82's permission whatever sharing is added.
84. **The customer quote states how many deliveries (call-offs) the delivery price covers** (Seth, 10 Nov 2026) — per quantity where a small quantity is priced on fewer drops; the Terms say the same.
85. **Print origination follows the print type** — colours follow the print unless typed; the plate follows when it was the press default (solid → cylinder) with its £; plain removes it; a mismatch is a check (CHV-2611-0158 charged 2 cylinders on a 1-colour print).
86. **Certainty is corroborated by broader evidence that agrees** — the narrowest match gives the value; a broader sample with a clear (≥ 50%) agreeing leader raises certainty (1 − (1 − narrow)(1 − broad × 0.6)); disagreement is noted, never applied; values never change.
87. **Run-history speeds: other paper weights count only within 10gsm** (× 0.75); further is a × 0.4 guesstimate, never the standard (51×38 on 1REEL has only run 65gsm Grease Resistant).
88. **Product order notes are structured machine constraints** — "DO NOT RUN ON 1RF OR 2RF — SIZE DIFFERENCE" (YF855 …) rules machines out with a reason; route comparison flags them, a check fires when the job sits on one (R34).
89. **Automatic choices never silently replace a user's choice; every auto-set field records who set it** (extends 79) — a stock line the estimator picks is kept; auto routing takes the best route on it and says when another reel is cheaper; a reel-width steer (lanes, offcut, £ per usable kg) guides the choice.
90. **Quantities are a customer requirement and are entered with the spec** (they decide the route); margins sit beside the pricing they set.
91. **Zhens are quoted at one operator to 5 Zhens** (Seth, 10 Nov 2026) — labour £20.29 ÷ 5 = £4.10/hr per Zhen. The crew ratio is a work-centre parameter (0.2 operators a machine), not hard-coded; a per-quote override is not decided (R31).
92. **Trunking per pallet = the collection charge ÷ the measured average load** (David Watkins, 10 Nov 2026): £150 a collection however full (a trailer takes 26); October 2026 averaged 19.4 pallets over 8 collections, so priced at **19 a collection = £7.89 a pallet space** (Seth to confirm, R33). Supersedes the ÷ 26 in ruling 75. The load factor is a reconciliation input refreshed from the 3PL's receipts.
93. **A job's despatch point is a per-job choice that costs differently** — despatched from Chevler direct, or via the 3PL (storage, RH&D, trunking). Whether same/next-day pallets should skip the 3PL is Seth's decision (R35); the fulfilment model must support both.
94. *(Input order and route-list order amended by rulings 96–97, 11 Nov 2026.)* **The estimator screen is laid out around the price** (Seth, 10 Nov 2026 — sandbox board-demo redesign; a UX reference, not a spec): inputs on the left in flow order (product with quantities and packing → route → material piece → price → delivery → quote details); a sticky summary on the right (price per 1,000 at the chosen quantity, every quantity, GP / NP, the route in use, the checks once, Generate). Closed, the route list shows the proven route, the cheapest and the job's own; the rest on request. One price row per quantity with its margin and an "on quote" tick. Colours have one job each (red = required input, amber = a check, green = the recommended route, ink = the main action); confidence is never coloured (low = a dashed outline). Explanations, evidence and workings are closed by default.
95. **A quote can carry options — model a Quote with option lines** (Seth, 10 Nov 2026). Each option is a **full copy of the job run through the same rules** (route, paper rule, origination follows print, packing), never a one-field re-price: one change (1 → 2 colours) moves the conversion, plates, paper and route. The sandbox proved it with a 36-case matrix (Duplicate + a change = the same change made alone, 5 jobs on every template). Each line holds its own spec snapshot, route, prices and blueprint; customer, currency, lead time and terms sit on the quote; accepting an option makes that line the order. Comparing options shows each line's price per quantity, the difference against the first, and **what differs from the first** in the form's words. **The customer document shows each option's prices only**; differences and margins stay internal. Sandbox: Part 1 (on-screen options + compare) built; Part 2 (one quote ref with options, customer PDF) planned.
96. **The route in use is always the first row of the route list** (Seth, 11 Nov 2026 — "you could be forgiven for thinking that 3REEL is the chosen route"). It is marked In use, followed by the recommended (proven) route, then the cheapest, with the rest on request; choosing another route moves it to the top. A job whose route isn't a standard candidate (its own layout) still gets a row, priced from the job as entered. The comparison column compares against the recommended route, else the route in use. Supersedes ruling 94's closed-list order. Whatever candidacy returns, the screen must say first which route the job is on.
97. **The estimator is one collapsible section per step, in the job's order** (Seth, 11 Nov 2026; UX reference, not a spec): Product → Packing → Route (Print · Machine · Tool · Material piece & conversion) → Price → Delivery → Quote details → Workings & details.
    - **Print type** is a customer requirement and stays with the product; **Route → Print** holds how it's printed (the press, press web, pre-slit, press speed, origination). On a plain job the conversion sits with the material piece.
    - **Production history** ("how we've run similar products") sits inside Route as the evidence for the route.
    - **Each section** has an icon; closed, it shows its key facts as pills and, in red, any input it still needs. Open/closed is remembered per user.
    - Supersedes ruling 94's input order. The right-hand summary, colour roles and detail-behind-a-click stand. The guided flow (§2) should follow this order.
98. **Packing is costed from the pack build by default** (Seth, 11 Nov 2026): the sandbox's new and Access-loaded jobs now default to sleeve & pack quantities (one sleeve per sleeve qty, one carton per pack qty, at their £ each). Before, the default was "by weight" (product kg × an unconfirmed £/kg per template). Recalled jobs keep their basis. Measured effect on five sandbox jobs: −3% to +1% on price. For Oracle, packing is a **bill of packaging components** (sleeve, carton, pallet — each a stock-coded material with a cost) driven by the job's pack build; a £/kg estimate is only a labelled fallback when the build is unknown. A blank component quantity must be flagged, never silently costed at £0 (the sandbox prices it at £0 with a check).
99. **The product is the paper; the routing chooses the reel** (Seth, 11 Nov 2026: "auto choose the best reel width with confidence … the cheapest option with the least waste, and does that then match up with what has been previously run — that may not be the best option").
    - **Product spec:** the material grade + weight (a material family), never a stock line.
    - **Routing:** selects the stock item (reel width) by all-in cost on the route. Reels within 0.5% count as the same price; among them the reel this size has mostly been made from wins (when that history is ≥ 50% sure), else the one with less offcut. Decided by Seth the same day after a study of 213 Reel Fed products: least-offcut-first moved most of its changes away from the reels production runs for ~0.5 points of offcut; history-first changes 12 of 151 jobs (~£1.36 an order) and matches the run reel on 107 of 151 (from 82). The study also raised two costing questions for Lewys: pre-slitting a 1,050 for the Narrow Reeler prices 15–29% dearer than a narrow mill reel on small printed runs (pre-slit per job vs slit for stock?), and 285/300mm slit reels bought at width price 8–17% cheaper than slitting the mill reel for big plain cases (are the slit-reel prices and stock right?).
    - **Evidence on each choice:** the price gap, and the share of this size's past orders made from that reel (BOM mother reel, weight within 1gsm, recent orders weighted, certainty = share × n ÷ (n + 10)).
    - **History is advisory:** the cheapest, least-waste reel is recommended even when we usually ran another; the screen shows the disagreement and the user can override (kept as their choice).
    - **Printed work:** every reel of the paper is a candidate on every press that can take it (Narrow ≤ 526mm as is, wider pre-slit; Wide the wide reels).
    - **Sandbox:** `reelHistory` / `leastWasteNearTie` (route-optimiser.ts), `printRouteOptions(…, {allReels})`, `paperOptions` / `defaultLineForPaper` (cases-material-lines.ts); live 11 Nov 2026.
100. **Route steps in decision order; one-at-a-time sections** (Seth, 11 Nov 2026; UX reference): the route's steps show in the order they decide each other — Machine → Tool → Material piece & conversion → Print (machine → die → web → reel and press → plates); production order is the S&R / work order's job. A frozen strip of section links (needs-input count, done tick) and a per-user choice of one section open at a time or several; one-at-a-time means exactly one open, always. Supersedes ruling 97's Route sub-order.
101. **Sales invoices are evidence next to production history** (Seth, 11 Nov 2026). The quote screen shows what this product and like products actually sold for recently: low / median / high £ per 1,000, each with its quantity, over a chosen period (30 / 60 / 120 days, 6 / 12 / 24 / 36 months; **default 12 months** — "historical data is not much use"), blank when there's none, and a median near the job's own quantity (half to twice it). **The typical price counts each price agreement (customer × price) once**, not each invoice: a call-off contract invoiced on every delivery otherwise out-votes everyone. Sandbox source: the Sage Line 50 export, anonymised to [date, units, £/1,000, buyer number] (`sales-prices.ts`, `scripts/extract-sales-prices.py`); Oracle should take Sage invoices on a feed and link them to orders. A price-against-quantity chart was tried and dropped ("it doesn't work").
102. **The similar-products evidence is filterable over the full history** (Seth, 11 Nov 2026): Code, Material, Machine, Mother reel, Print (search + multi-select) and Strokes/min, each option counted with the other filters applied; paged, compact rows; the mother reel its own column. Not a top-N list.
103. **Flexo sheets are printed from reels only** (Seth, 12 Nov 2026: "we do not have a print press that takes sheets, only reels"). A sheet job's spec is the paper (grade + weight); the route chooses one of its **mill reels**. Stocked sheets — and slit reels sold by length, which the workbook's "@ 4000m" rows disguise as 4,000mm sheets — are never candidates for the sheet-printing route. Material records carry an explicit form (mill reel / slit reel / sheet), never inferred from a length column. A job saved on a stocked sheet re-prices as saved, flagged. Same paper → reel split as ruling 99. Sandbox: `main-material-lines.ts`, the `stocked-sheet` check; live 12 Nov 2026.
104. **The sheet reel is chosen by utilisation, costed all-in** (Lewys, Teams call 12 Nov 2026; sandbox production-knowledge §42). "As close to 100% as possible": 7–8 jobs in 10 fit the 516mm reel well enough and avoid the Slitter (his "MCE", most cost-effective); otherwise a wider reel is slit first — 355 × 354 at 39gsm GP: 516 poor, 918 77%, **1140 93%**, 1315 80% → the 1140, slit (39gsm is slit all the time, no burden). The Slitter step follows the reel automatically (a reel wider than the Reel-Sheet takes). Oracle costs every mill reel of the paper on the route — the slitting pass and offcut on the wide reels, the poorer utilisation on the narrow one — and ranks them (★ cheapest, auto unless the user picks), never "516 first" by rule. **Regression point (not a target):** Lewys' quote £39.20 / £37.63 / £37.00 / £36.53 per 1,000 (75k–500k, 9% NP) is matched to the penny by the sandbox engine with the bad-debt allowance at 0; the live tool quotes +1.17% because of the 0.82% allowance (4 Nov 2026).
105. **Better sizes: offer the size that fits the cutter** (Seth, 12 Nov 2026, after the Ecoluxe calc; Lewys: 355 → 354 "because our cut length is 354 … otherwise someone would be paying for waste"). Search nearby sizes (±max(50mm, 20%), 1mm steps) on the paper's mill reels × the print type's allowed cuts × both orientations (never Registered), utilisation floored as the engine does; list up to 5, each priced on its own reel and cut against the job. **The Top Pick rule is a user option:** *nearest to ~100%* (≥ 99%, smaller first — the default) or *smallest change that helps* (≥ 5 points better, smaller first); the other rule's pick always stays listed, tagged ("Nearest 100%" / "Smallest change"); the quote records which rule was used. At 355 × 355 / 39gsm the two give 328 × 354 (99%, −27mm) and 355 × 354 (93%). **Already at ~100%:** no Top Pick, but the other sizes nearby at ~100% on another reel / cut / layout stay listed ("I still want to … look at the options"). A size change is the customer's to agree — nothing changes until the user picks one. Sandbox: `sheet-size-alternatives.ts`.
106. **One estimator layout for every product type** (Seth, 12 Nov 2026; UX reference with rulings 94 and 100): the flexo-sheet estimator took the Cases layout — sections in the job's order (Product → Layout (cut length, better sizes — straight under Product, as they answer the size question) → Packing → Material → Price → Delivery → Advanced), the frozen strip, one-at-a-time, and a summary column whose **first card is the product at a glance** (size, paper, reel or stock, print type, colours, utilisation W × L with the cut and outs); **quote options (Duplicate this job, Compare) for every product type**, not just cases; **quantities entered in the job's natural unit** (thousands of sheets / discs / liners, counts of reels), stored in base units. The internal blueprint follows the screen order.
107. **Proven means proven for this kind of job: printed by printed, plain by plain** (Seth, 12 Nov 2026; refines ruling 63). CHV-2611-0189, a printed 45 × 25 39gsm, was sent to 9REEL by 674 orders that were all plain (3-up from a bought 285mm slit reel). Every printed 45 × 25 ran single-head from a 516 reel (ED330 / AX810 on 4REEL, live Oct 2026; WAB271–274 on 5REEL, 2021). The single-head routes priced about half (£9 vs £17.63 per 1,000 all-in), in line with what the printed precedent sold for (£5.73–£7.96 per 1,000, last 12 months). Same-size history counts only when printed the same way; unrecorded print counts; a product's own history always counts. In time, match the print process too. **Open:** proven by the die rather than the exact machine (one die fits 1–5REEL in the sandbox's tool records) waits on Julian — "are RF1–5 dies interchangeable?" (§7 item 8). Sandbox: `provenMachine(…, {printed})`, `accessPrinted`; live 12 Nov 2026.
108. **A mother reel is a stock-item reference, never a free number** (Seth, 12 Nov 2026). 0189 was priced on a typed 1,050mm mother that 39gsm GP isn't bought in (516 / 918 / 1,140 / 1,315), so its offcut and pre-slit were worked on a reel nobody buys; the price effect happened to be small (~£9 an order). Oracle picks the mother from the paper's stocked reels; the sandbox flags a mismatch (`mother-reel-stock`, attention).
109. **Machine rates are calculated in calibration from Lewys's 2026-27 cost model structure** (Lewys, Teams call 12 Nov 2026; sandbox production-knowledge §44, source S21; fills in ruling 25 and closes R18). The workbook is the data shape:
    - **Machine register:** cell, costing group, building, m², number of physical machines on the row, operators, and a dated status (Active / Planned Removal / Planned Installation / Removed).
    - **Shift calendar:** shift start/finish/break, shifts a week, working days per month after shutdowns.
    - **Capacity per machine × shift:** planned downtime 5%, budgeted utilisation 85% ("time on productive orders"), counted toward recovery or not (nights not), effective from/to.
    - **Labour cost per grade × shift:** basic, shift premium, allowances, employer NI rate and threshold, pension, holiday, sickness, other absence, labour efficiency. The grades are Grade 3 machine packer, Grade 1, Print, Slitter operator, Engineer and Cleaner; there is no Grade 2.
    - **Labour pools:** available hours against the hours needed at capacity give the labour availability factor and the labour-adjusted hours.
    - **Overhead budget lines × recovery pool × driver:** property by m²; indirect labour by labour-weighted hours; general and maintenance by productive hours; electricity by building kWh, then hours; gas 50% to the Chevlers; depreciation per asset category with its own basis. Storage & despatch and S&A sit outside the machine rates, and S&A is a commercial % of budget sales.
    - **Outputs per machine × shift:** O (overhead ÷ normal hours) and P (overhead ÷ labour-adjusted hours), both kept, plus labour.
    - **Scenarios** become effective-dated calibration sets, so rates re-run when the budget, hours, headcount or machine list change (Lewys built it to Nov 2028 for the 2027-28 update).
    - **Reference:** sandbox `scripts/cost-model-26-27-remodel.py` reproduces every machine to the penny. The workbook (individual pay) stays out of both repos.
110. **No engineer charge on any machine** (Lewys, 12 Nov 2026; confirms the sandbox's 26 Oct finding). Engineering labour is in the indirect-labour pool (£496,599 in 2026-27). Set-up time is costed at the machine's own rate; there is no separate engineer or make-ready premium.
111. **A register row can be a cell of several machines with a shared crew** (Lewys, 12 Nov 2026: "your Zhens are in cells of 5"). The rate per physical machine = the cell rate ÷ machines in the cell. One Zhen = cell ÷ 5, matching the quoting standard of five to an operator (rulings 70, 91). Planning still schedules each Zhen. Whether the Chevlers (4 / 1.5 operators), Calmu, Vac Wrap and VP16 (2 / 0.5) rows are cells is R39.
112. **Rate recovery follows the machines actually running, read from dated machine status and dated headcount** (Seth, 12 Nov 2026: much of the restructure is not happening, for lack of funds). In the 2026-27 workbook every row is "Existing" while ten machines are Planned Removal. Those ten create the Grade 3 shortfall: days demand 31,620 h against 17,723 h available; without them it is 16,563 h, so there is no shortfall. Status and headcount are living calibration data, not a one-off assumption. The 2026-27 basis itself is open decision 9.
113. **A die fits the machines it has run on, never a group tag** (Seth, 13 Nov 2026; sandbox hand-over 2026-11-13, production-knowledge §20 addendum; settles the data side of R25).
    - **Rule:** each Access die tagged "1-5REEL" / "6-7REEL" is booked to every machine of its group with **orders** for its size since Dec 2010 (the proven rule's size match; products never ordered don't count).
    - **Result:** 52 dies to one machine; 6 to two (40×26, 41×25, 44×32, 45×25, 51×32, 51×38 — Julian: two dies, or one that moves?); 6 with no orders → reference (listed, never routed, low data confidence, until Stuart / Julian say).
    - **Acceptance check:** no machine that has run a size with orders loses that size's die.
    - **Tools are referenced by id in Oracle**, never by name (the sandbox matches by name, so it kept the Access names).
    - **Caveat:** Access holds one route per product. Oracle's work orders record the actual machine per job and refine the bookings.
    - **Port:** sandbox `die-bookings.ts` (`bookGroupDies`) as the seeding rule.
114. **A long Random Repeat sheet is printed reel-to-reel and cut on the Sheeter** (Seth, 17 Nov 2026; sandbox hand-over 2026-11-17, production-knowledge §45). A Random Repeat sheet longer than the Reel-Sheet's longest repeat (489mm) goes Reel-Reel press → Sheeter, cut at any length in the Sheeter's range (375–1,500mm; real limits R28). Registered keeps the repeat list, because the cut has to land on the print. The cut rule is machine data × print type: Registered = the repeat list; Random past every repeat = the Sheeter range; Plain = the Sheeter range. The workbook routed it but returned no cut, so the job couldn't be priced. **Regression point (not a target):** 600 × 900 GP, 2 colours random, turned across the 918 reel, cut 600 (98%), Large Reel-Reel → Sheeter → Guillotine → Packing, £149.34 per 1,000 at 15k (code seed rates, 8% NP); Better sizes offers 570 × 900 (2 across the 1,140, 100%) about £25 per 1,000 less. Search tries the turned cuts when a sheet auto-rotates, and lists a Sheeter cut once per reel × outs.
115. **Silicone-treated papers can't be printed** (Seth, 17 Nov 2026). STGP (Silidor, white and natural) and STVP (silicone vegetable parchment). Oracle gives the material a **printable** flag (not a description match, as the sandbox does); route candidacy for printed work skips unprintable paper, and the estimator says why. Stock fact: no 34gsm greaseproof is stocked. The lightest GP is 39gsm (516 / 918 / 1,140 / 1,315); the only 34gsm line is a 340mm White Grease Resistant reel, so a 34gsm GP enquiry is quoted on 39gsm.
116. **Speeds are strokes per minute of the die fitted** (Seth, 17 Nov 2026, from YSB508; production-knowledge §39 addendum). Output per minute = strokes × the die's pieces per stroke. When seeding from Access, the run factor (output per hour) is converted with the pieces per stroke of the die the product ran on: RF Wrap's fixed 2-up, else the one ready die for the size on that machine, else the machine's standard. Never use a machine-wide constant. YSB508 (44 × 30, CALMU 4-up) read 124/min where it runs 31 strokes. Workbook check: RF Wrap 10 × 2-up, CALMU 28 × 4, MUF01 twin 18.5–26 × 2. Imported values stay unverified (R14).
117. **A BOM line's quantity unit is explicit** (Seth, 17 Nov 2026, from YSB508; production-knowledge §39 addendum). In Access, a mill reel with no length on a Reel Fed BOM carries its QPA in **kg per 1,000** (YSB508's 516mm at 0.8901 kg ≡ WIBA05's 516 × 2,000m at 0.01725 reels per 1,000), and the CALMU runs the 516 as bought. Extract rule: reel × 2,000m, QPA = kg ÷ (width m × 2,000 × gsm ÷ 1,000), conversion None when Plain (4 of 6,659 products). Oracle stores the unit (kg / reels / m / sheets per 1,000) and never infers it from a blank length (same lesson as ruling 103).
118. **A screen shows only the numbers that price** (Seth, 17 Nov 2026: "if a number isn't being used for costing, why are we displaying it?"). The work-centre form shows the inputs the engine reads. Breakdowns (machine £, labour £, engineer £) belong to calibration (ruling 109), shown as the calculation that produced the rate.
119. **A calibration-data correction is one reviewed change set** (pattern, 17 Nov 2026): a preview, then one audited, rollbackable edit; repeat presses do nothing, and the prompt shows only while the data still differs. Sandbox examples: removing the engineer premium on the nine live work centres it remained on (ruling 110), and booking group dies (ruling 113). Oracle seeds work centres with no engineer or make-ready premium, so there is nothing to port.
120. **Print origination applies to every printed product, sheets / reels / discs / liners included** (Seth, 17 Nov 2026; sandbox hand-over 2026-11-17 addendum, production-knowledge §46). The sandbox's Main estimator had none, so printed Main quotes carried no plate cost. The press a job routes to prints from one plate per colour; Main's Small / Large Reel-Reel are the Narrow / Wide Reelers, so one Print Tools price table (press × plate kind, £/colour) serves every product. Default a stereo where the press takes one (rulings 43, 85). Upfront = a one-off line; amortised = at cost (ruling 60) for every product family, with the margins shown on an explicit "less at cost" base so GP % and NP % multiply out by hand. The job records the press the plates were priced for; a route change that moves the press re-prices them, and a mismatch is a check. Repeat order = held, no charge. Live check the same day: the engineer premium is off every live work centre (ruling 110 done); Sheeter and Slitter conversion make-ready are still the old £50.15 / £32.78 against the S7 £62.33 / £45.18.
121. **One machine-hour rate and make-ready time per machine, read by every product family** (Seth, 18–19 Nov 2026; sandbox shared settings live 19 Nov). Set-up = make-ready hours × the machine's rate; running time where speeds are known. No per-estimator copies; a template quirk may never override a shared rate (the New Chevler £0.40/kg conversion quirk under-priced a Reel-Sheet job ~£1.76/1,000 until Seth blanked it, 19 Nov). Live effect on Main: printed sheet 10k +12%, plain sheet 20k +15%, plain reel −13%, liners ~+5%.
122. **Registered print is a route constraint** (Stuart + Hannah, 19 Nov 2026): printed in register only on the Reel-Sheet (or Litho), sheeted only at the register repeats 305 / 425 / 489mm, never reel-to-reel then sheeted (the Sheeter can't cut in register); plates normally a stereo per colour (cylinder for fine designs / long runners); colours and ink as Random. Registered cases: Reel-Sheet → PUNCH → Calvi / Éclair / Chevlers / cups; wraps on the Zhens; none of Access's 154 registered products ran on a reel. A registered job is proven only by registered history. The colour count is a product attribute Oracle must record (Access doesn't).
123. **The Calvi and the jogger** (Hannah, 19 Nov 2026): Calvi ~20–25 strokes/min, temperamental; nest 16–18 at 50gsm on 51 × 38, each nest weighed; output never interleaved (the machine tabs cups in set counts). The jogger is a vibrating table that squares the sheet stack before punching — a real Access routing step whose time is undecided (R41).
124. **Minimum order value = £1,000 of goods + origination** (Seth, 19 Nov 2026): goods ex-VAT at each quoted quantity; origination and any delivery line on top; an advisory at quote time with the quantity / net margin that reaches it — never a silent price change.
125. **Quoting entry: "type in the code, or the size, material, print & qtys and a route starts appearing"** (Seth, 19 Nov 2026). From a product code: spec, proven route and prices; from a bare spec: candidate routes ranked proven-first then price. The sandbox did it for UJ002 (51 × 38 registered → Calvi) once registered print existed — the acceptance test for Oracle's quoting entry.
126. **A full load goes on a dedicated truck; a carrier price list has vehicle rates as well as network rates** (Seth, 1 Dec 2026; sandbox hand-over 2026-12-01, production-knowledge §49). CHV-2612-0198 priced 26 pallets to Bradford on PlasPac's per-pallet 5+ rate (£1,286.49 + 15%) where PlasPac charged £725 for a full truck (Apr 2026). A vehicle takes 26 standard pallets; a consignment is priced as the cheapest mix of whole vehicles and network pallets; part pallets stay on the network. *Amended 1 Dec 2026 (afternoon, David Watkins):* PlasPac have **no full-load rate card** — each load is outsourced and quoted on the day; only Speedibake (Bradford) so far, **£750** last paid (Sept 2026), superseding the £795 assumption. A vehicle rate is therefore a **dated spot quote with a source**: store each quoted load (area, date, price, who quoted) and price from the latest for the area with a confidence and an expiry; prompt for a fresh quote when estimated or stale. The sandbox lists BD at £750 and estimates other mainland areas as the card's price for 15 pallets (≈ £742 to BD), with an advisory check (`full-load-quote`) asking for PlasPac's price before issuing an estimated one. YSB508 £1,479.46 → £862.50.
127. **One carton definition per product, used by both the packaging cost and the pallet count** (CHV-2612-0199, 1 Dec 2026): Access's WNJP60 pack (22,680) and carton BOM (16,000 a carton) disagree; the extract must reconcile and flag (R44). When quantities share a delivery price because they fit the same pallet size, say why (cartons, % of a pallet) — the carrier charges by pallet size.
128. **The reel blank rule is per shape; a brim case adds the brim** (finding, 1 Dec 2026): all 18 Access Brim Cases use 8–14mm a side more reel than base + 2 × wall + 6 (YSB508 44 × 30: 34.5mm a case against the rule's 27.5mm on a 4-up CALMU die). Where the rule can't see the shape, the product's measured BOM wins; show QPA as mm of reel per case and cases per reel; measured yield per works order is the final truth (R45).
129. **Don't port the workbook's Reel Fed MOQ** (finding, 1 Dec 2026): full set = cases per reel × (1 − waste) × nest only equals a mother reel slit up when nest = lanes. Derive an MOQ from the material committed (a mother reel and its slit reels, a sheet run); the definition is Seth + Lewys's to make (R46).
130. **Every work centre needs a set-up time before it can price** (finding, 1 Dec 2026): the sandbox's live settings have no die-change time for 10REEL or 11REEL, so every job on them was priced with £0 set-up (e.g. WFC22 £11.53 a 1,000 at 62k; £14.06 with 2 hours like 1–7REEL). A missing set-up is a validation error, not zero; an intentional zero carries its reason (R47).
131. **A press after a slitter runs a slit web carrying several items across** (CHV-2612-0201, 2 Dec 2026; sandbox hand-over 2026-12-02): Sabert 219 × 174 on the 1,315 reel is slit into 3 × 438mm webs, 2 across each, printed and sheeted on the Reel-Sheet at 348, guillotined 2 × 2 (Elliott confirmed). The sandbox check had tested the press against one 219mm sheet. A slitting step records its webs (mother → N webs × items across + edge trim); every downstream width rule is checked against the web the machine actually runs, the narrowest against the minimum.
132. **The Reel-Sheet (RTS flexo) takes 525mm maximum** (Seth, 2 Dec 2026): supersedes 526 (Main workbook) and 516 (Stuart); min 275mm. The Narrow Reeler stays 526. Resolves R40.
133. **The Reel-Sheet's cut lengths are its gears** (Elliott, 2 Dec 2026): 354mm confirmed, 348mm probable. A gear is a machine attribute with a confirmed / probable status, not a free cut-length list (R48). 39gsm GP standard reels: 516 / 918 / 1,315mm.
134. **Cut allowance is a route default with a per-job override** (Seth, 2 Dec 2026: no 10mm on Main finished sheets, "but would like the option to manually add a margin default=0"): one concept, mm along the web each cut holds beyond outs along × length; default 0 for finished sheets, 10 for sheets guillotined for the Zhen (ruling-era §2 wrap rule). It changes outs along, never the width.
135. **The job card shows the imposition and where the paper goes** (Seth, 2 Dec 2026: "show me the number out and waste as a visual representation"): the material piece to scale with the items, slit lines and each trim strip (mm, %, kg, why), then product + trim + running waste per machine + make-ready = paper bought at the quantity — the material requirement for purchasing and the yardstick for actual issues per works order. The sandbox's Main S&R infers sequence and set-up hours (set-up £ ÷ make-ready £/hr) and lacks make-ready spoilage; Oracle's route has them natively.
136. **Every product type carries the delivery line and a packing spec, sheets and reels included** (Seth, 2 Dec 2026, "as per the cases estimator"): the Cases PlasPac model on Main — making price incl. 3PL storage + handling, delivery per quantity as its own line; a reel is its own carton (reels a pallet); one packing spec per product (ruling 127). Builds are suggested from the Access outer cartons (same size + weight, then nearby sizes; orders × recency; a certainty) until confirmed (R49). Default via the 3PL until the routing map says otherwise (R50).
137. **A packing spec prints part by part on the customer document** (Seth, 2 Dec 2026, sandbox hand-over 2026-12-02 addendum: "use history data to accurately predict and select this with the option to add it to the quote"): Main quotes carry the pack size (Access: 4,336 of 4,360 sheet products record one, 500 on 87%; same size + weight groups agree 91% on average), predicted like the pallet build. The packing spec (ruling 127) has parts — pack (units + wrap), carton (units / packs), pallet (cartons) — each with its own source and confidence; the customer document prints a part only when confirmed or above the bar (90%), so a sure pack isn't held back by an unsure pallet build; the estimator can switch it on / off or confirm it with a note, and the decision and any override are recorded on the quote. Confirmed specs replace history as orders repeat (R49).

## 3. One cost engine

A pure, tested, zero-I/O module (`engine/` — the sandbox discipline: no Express, no fs, no Date,
params in / cost breakdown out), replacing ERP v1's `calcPrintedSheet` + `calcFormingCase` and the
sandbox's seven engines. One pipeline for every family:

```
spec
 → candidate routes            capability data (process, output, widths, colours, gsm) +
                               tool compatibility; NEVER hardcoded machine codes
 → per route: ordered steps    from routing rules + the spec (print, slit/sheet, form, guillotine,
                               punch, pack) — steps are data, incl. composition (press+Sheeter)
 → each step costed by TIME    time = work ÷ (standard speed × efficiency × productivity factor)
                               rate = the machine's S7 carriage-stripped £/hr (machine + labour,
                               crew-aware); setup = die-change/setup standards × MR rate;
                               waste applied per step, named (startup, running, trim, material)
 → material                    grade → width (the die's web — one staggered reel feeds all heads;
                               QPA = blank ÷ heads ÷ reel m; else mother ÷ lanes) → dated preferred
                               price; weight = the single source for packing/delivery/logistics
 → packing                     real quantities when known, £/kg basis otherwise
 → overheads                   named pots recovered on a declared basis (see §4 — NOT silently
                               value-%), FOC, admin
 → margin                      target NP on the MAKING price
 → outputs                     making price per 1,000/reel · delivery line (separate) · tooling &
                               origination (amortised or one-off) · S&R · full snapshot
```

Family configuration is data (which steps, which guides, which checks) — not per-family engines.
**Litho is a routing through this same engine** (LITHO work centre at the S7 rate + guillotine +
packing): the Ecoluxe £/kg-annual-pot model is retired, with the difference quantified against the
live Ecoluxe during parallel running, never silently.

Unifications this forces (v1's divergences, resolved once): one labour treatment (in the machine
rate via crew — never also a per-kg pool: v1's printed path double-counts), one FOC treatment
(always applied), ink by print process (v1 always charged litho ink), tooling/origination actually
costed, every constant a parameter (v1's 250 sheets / 432mm / 500kg/hr / 36 strokes/min / 7000
sheets/hr all become named, seeded, editable values).

**Testing contract**: unit tests on every pipeline stage; golden regression against BOTH oracles —
the sandbox's engines (its 447 Cases + Main fixtures re-expressed as expected-divergence tables:
each delta explained by a named rate/method change) and ERP v1's calculators for its three seeded
products. No family cuts over until its divergence table is reviewed and its rates signed off.

## 4. Entity model & the data reconciliation register

Entities (schema re-designed fresh — Oracle is not bound by v1's "never restructure" rule — but
deliberately close to v1's shapes, which were right): Customers · Materials/Widths/SupplierPrices ·
Stock (reels) · Machines (capabilities + rates + run standards + multi-machine standards) ·
Tools/Dies · Products (incl. saved-product semantics: status, history, facets) · Quotes (thread
stage 1: line items, route comparison, snapshot, checks, S&R) · Parameters (versioned, audited) ·
Users/Permissions (per-user grants + discount limits — v1 gap #4) · the **platform change log**
(append-only, field-level, rollback, view-logging — v1 gap #3, as infrastructure).

**The rate story — three lineages become one.** This is the register of every known conflict; each
must be resolved (owner named) before the affected family cuts over:

| # | Conflict | Position at founding | Owner / gate |
|---|---|---|---|
| R1 | Machine hourly rates: ERP v1 seeds = pre-S7 carriage-INCLUSIVE (LITHO 46.83, WIDE-REELER 71.11, formers flat 40.64 — the misapplied RF1–7 rate) vs **S7 carriage-stripped per-machine** (RF1–7 36.98, 8/10/11REEL 77.41, 9REEL 104.72, Wide 58.30, Narrow 51.17…) | **S7 stripped is the truth** (fulfilment is per-job, never in the hour) | Lewys cross-check; Stuart Q2 reply. **14 Oct:** Stuart's own YF855 quote reproduces to the penny at the OLD 8REEL £61.90 — at S7 £77.41 it is +7–8%; and with 8RF dismantled, 10RF absorbs its hours (the 8REEL rate assumed only 1,377 h/yr, so it is volume-sensitive) — re-model. **15 Oct:** Lewys — review running hours across ALL machines and current shift patterns/FTE before re-rating; rates refresh from next year's budget once accepted. **26 Oct:** Lewys agrees 10/11REEL are too high (allocation, not data); he rebuilds after the redundancy costs are confirmed, adding 10 + 11 and dropping 8; budget table received (R18) |
| R2 | 11REEL has no modelled rate (bought this financial year) | 8REEL-class proxy, flagged — Lewys thinks the stand-in may be 9REEL; checking. **23–26 Oct:** proxy agreed too high (Seth + Lewys); 11REEL idle since its customer was lost (ruling 26); 9REEL is a triple head so not a like-for-like stand-in; twin head = 1 operator | Lewys to model (drivers, R18) |
| R3 | Base labour £19.33 (S7, Mar) vs £20.29 (Lewys, Oct) | **RESOLVED 15 Oct: £20.29** (other grades £25.69/£23.91 to confirm) | Lewys |
| R4 | Efficiency/productivity: 85% assumed vs ~70% observed (v1's OI-1) — and S7's hours assume 85% | adopt v1's `productivity_factor` design; seed from the baseline exercise. **15 Oct (Lewys):** ONE efficiency per machine, from the productivity reports/timesheets (9 months; 10RF ≈ 93%) — replaces both the 85% and the quotes' 75% | Hannah extract → Lewys validate (v1's procedure docs) |
| R5 | Overhead pots: v1 profile (labour £117,467 / 80,000kg / admin 15.5%) vs sandbox factory params vs S7 pots | rebase from S7 + current accounts at founding; versioned profile | Lewys |
| R6 | Material prices 539 days old in v1; sandbox catalogue has reconciliation candidates | refresh at founding; dated prices mandatory thereafter. **13 Oct:** mill reels also need live/dormant/obsolete status from the stock file — SP 90's historic 1040mm mother is OBSOLETE, the live buy is the 1065mm FSC line; one price-list row per grade hides this. **27 Oct:** the sandbox's Cases material list is the workbook's 13 Aug snapshot, not the stock file (GP Kraft 50 has one line, 101759 at 960mm; AX312's 526mm kraft reel is dormant) — Oracle's Materials come from the stock file with status, and quotes pick a stock line (ruling 32) | Lewys/purchasing |
| R7 | Die data: S8 register (385 dies, rated speeds, feed waste, heads) vs v1 harvest tooling-cases.json (612 sizes, 601 unlinked die refs) | S8 is primary; harvest fills gaps; measured webs still to collect. **23 Oct:** S9 = Stuart's 2013 crimped-case catalogue (491 sizes, no die refs/heads/speeds) imported in the sandbox as reference-only dies (ruling 28) — 325 new sizes + 17 probable second dies on another machine family; conflicts and conditions (lost / toothless / cannibalised / not commissioned) with Stuart. **27 Oct:** measured webs on multi-head dies are now needed for route choice (ruling 33) — first: 51x38 10REEL 2-up = 263mm | Tim (register owner); Stuart (S9 questions) |
| R8 | Speeds: die RATED vs Stuart's quoting bands | rated = Standard, bands warn (decided 12 Oct) — bands maintained as production rules. **14 Oct:** rated speeds from Access proved unreliable (R14) — rated stays a Standard only once verified **10 Nov: SUPERSEDED (ruling 80)** — run history first, then the die's rated speed; the bands are retired. | Stuart |
| R9 | CHEVS ×(2÷1.5) template quirk vs S7 rate (~12% if it only means crew) | **RESOLVED 15 Oct (Lewys): the uplift is real crew** — one packer serves three Chevlers; Oracle's explicit CHEVS crew includes it (the quirk itself is not carried) **4 Nov: SUPERSEDED (ruling 57)** — the uplift is labour only: £20.94 + 2 × £20.29 = £61.52/hr. **10 Nov: SUPERSEDED again (ruling 71)** — 1.5 operators, £51.37/hr (Lewys). | Lewys/Stuart |
| R10 | Delivery: flat % vs real fulfilment | §11 architecture native; % interim. **13 Oct — call-off orders are a first-class case** (e.g. 1m/year over ~6 drops, common): a flat % cannot see the drop count, so delivery must price drops × (pallets/drop × zone rate) + storage dwell, with the batching question (one run + storage vs several runs + set-ups) surfaced. v1's harvest carriage seeds (UK £50/pallet, IRE/SCO £65) are the interim per-drop numbers. **14 Oct:** pallet builds now known for 3,203 products via the carton (ruling 7); ~3,450 (mostly sheets) still need one (R15). **15 Oct (Lewys):** agreed — PlasPac rate cards + ~15% delivery margin; the 4.5% pot also covers storage, dispatch, rebates and charged shipments | Seth → PlasPac tariff |
| R11 | Packing £/kg seeds unconfirmed | carried, flagged | Stuart |
| R12 | Overhead recovery basis (admin/S&A as value-%) | carried at founding, flagged as the post-delivery follow-up (same critique as §11). **15 Oct:** on Stuart's YF855 the 1m order carries £612 of S&A vs £95 on the 100k — 6.5× for one order each; proposal to Lewys: per-order costs → a fixed per-order charge, truly value-linked costs (credit insurance, bad debt, commission) stay a small %, delivery → its own line; also reconcile S&A 15.5% (templates) vs 14.1% + 7.7% margin of safety (S7). **15 Oct (Lewys):** 15.5% stays (reforecast 15.6%); method open — machine-hour rates (Lewys) vs per-order + small value-linked % (Seth); a £50k/yr bad-debt allowance added as its own named parameter | Seth/Lewys |
| R13 | Oblong RF blank rule: evidenced from 65 historic BOMs (along-web = D2 + 2·D3 + 6–8mm trim) and, 14 Oct, the slit width = mother ÷ lanes of (D1 + 2·D3 + ≥10mm) — 49/61 products — but not yet confirmed by production | shipped in the sandbox 13–14 Oct; confirm both and the 10mm minimum | Stuart |
| R14 | Speeds from Access (die rated cycles, work-centre defaults, routing run factors) are unreliable — WBIG03's 6-7REEL die said 4/min, now 12 | every imported speed starts **unverified** (confidence system); verify machine by machine; route recommendations show the speed they rest on **4 Nov:** WWPK04 die rated 20/min vs its own routing 18k/hr (~15/min; WPAN13 the same, 154 orders) — €9.01 vs €10.18/1,000; a proven product's own routing speed should be the Standard. **10 Nov (ruling 80):** the run history replaces die ratings wherever a size has run on a machine; die / default speeds matter only where it hasn't. **17 Nov (ruling 116):** the history itself was converted with the machine's standard pieces a stroke, not the die's (CALMU 4-up read 4× its strokes); fixed per die. Values stay unverified. | Stuart / production |
| R15 | Pallet builds missing for ~3,450 products (no carton build — mostly sheets) | ask production / PlasPac for those only, not the whole range **10 Nov:** the sandbox suggests a pallet build from same-size history with a certainty (ruling 78); sizes with no history still need production / PlasPac. | Seth / production |
| R16 | 8RF dismantled; 26 Access order notes and historic routings/dies still name it | retire 8REEL; migrate dies, routings and notes to 10REEL at import. **23 Oct:** VP-16 decommissioned too (46 Access dies fit only VP-16) — historical, never routable (ruling 27); what replaces it on the sheet-fed route is open **4 Nov:** the Chev & VP16 template retired in the sandbox. | Seth / Stuart |
| R17 | Engineer make-ready premium: legacy rows add £29.50 engineer to the set-up rate (ZHEN-SP-15, MUF wrappers, VP6-H, cups, ÉCLAR) | **double counts** — engineering is inside the hourly rate (ruling 22); set-up costed at the machine rate | Seth (sandbox Settings decision) |
| R18 | Machine-rate drivers | **Supplied 12 Nov 2026 (ruling 109):** Lewys's 2026-27 workbook gives m², buildings, kWh by building, crew, shifts, capacity, labour build-up and every budget line with its driver; the factory pool is £1,289,702. What's still open is the basis (open decision 9) and the gaps (R39) | Lewys |
| R19 | Slitting tolerance (3mm over nominal) and the 5% offcut flag — seeded from the Access record, not confirmed by production; and whether RF2 is the preferred former among 1–5REEL for single-head work | seeded, flagged (rulings 30–31) | Hannah / Stuart |
| R20 | Saved products and historic quotes carry no slit-lane count, so they re-price without the offcut (sandbox: missing = legacy); products on a reel that doesn't divide need re-saving | migrate with lanes computed from mother + slit width, flagged for review | Seth |
| R21 | Packing standards: almost none recorded; history-weighted suggestions are reliable only where one machine group has a house standard (e.g. 10RF 660 / 19,800); weighting by sales units (91%) vs order counts (74%) to decide | collect from production (Hannah first: does RF2 pack 51×38 to 660 / 19,800?); decide the weighting **10 Nov:** history matches paper weights within 1gsm (ruling 77). | Seth / Hannah |
| R22 | Slitter rate: workbook flat £0.41/kg vs ~£0.04/kg on press time (400 m/min, SLITT £45.18/hr) — decides narrow vs wide on close calls and likely over-prices plain reel-fed slitting | Slitter's real speed (Stuart) + rate (Lewys); cost on time × rate **4 Nov:** Stuart adds £0.15/kg for slitting (the flat £0.41 is ~3×); Lewys asked for tonnes slit a year ÷ running hours. **9 Nov (Lewys):** Slitter and Reel-Sheet rates stand until his cost-model rebuild after the consultation (ruling 72). | Seth / Stuart / Lewys |
| R23 | Machine selection pools: machines in a group (RF 1–5) compete on measured efficiency; production picks whichever is free | decide pooling vs per-machine, and when capacity/availability enters (planning stage) **4 Nov:** proven before price (ruling 63) decides the recommendation where there is history; pooling/availability stay with planning. | Seth / production |
| R24 | Litho origination: the sandbox provision (£50 per plate per colour) vs the Ecoluxe calculator's own "origination" charge in its Live Calc parameters — same concept? | reconcile before porting litho quoting | Seth |
| R25 | Die fits: Access tags 49 reel-fed dies "1-5REEL" (read as fits any of RF1–5), but 40 of 49 have only ever run on ONE machine (none on more than two; 78×44×38: 406 orders, all RF1) | asked 4 Nov whether dies are machine-specific, what moving one costs, and whether a tool directory exists (machine, heads, web, speed, condition per die). **6 Nov:** of 73 reel-fed dies only 8 name one machine; 54 group-listed dies only ever ran on one; every size made in 3 years has a die on file. A later crimped-catalogue revision (2023) is to be combined with Stuart's 2013 one (condition notes kept, VP tags = gone). Shop-floor review with Julian Collis w/c 9 Nov **12 Nov:** review list built from the run history (sandbox `docs/sources/2026-11-12-rf-die-bookings-review.html`): 1-5REEL 49 dies — 40 one machine, 6 two, 3 never run, 6 sharing their size with another die; 6-7REEL 15 — 14 one machine, 1 never run. Seed a die's fitted machine(s) from it once Seth + Julian have reviewed it; never seed a group tag as "fits any" **13 Nov:** booked from the run history (ruling 113); open now only for the six two-machine dies (two dies or one that moves?) and the six with no orders. **17 Nov:** bookings live; the two questions go to Seth + Lewys (Julian for the shop floor) | Seth + Lewys / Julian Collis |
| R26 | Trunking factory → 3PL not in the New delivery model (was inside the old 4.5%) | per-pallet trunking rate in the fulfilment cost once known **RESOLVED 9 Nov (David Watkins): £150 per collection** (ruling 75); how full collections are → R33. | Lewys |
| R27 | 3PL dwell assumed 4 weeks; forward-dated contract stock (e.g. Woodland, Jul 2027) could sit ~34 weeks | real dwell by product type / customer; when forward stock is made; pallets-in-store from invoices **9 Nov:** default 48 hours (Sharon, ruling 73); billed per week started (ruling 74); forward-dated stock still per job. | Hannah / Lewys |
| R28 | Punch details: clickers = "swing heads"? does interleaving shrink the travel head's 610 × 1,000? when are 334-sheet lifts used? Reel-Sheet and Sheeter real cut-length limits (**17 Nov:** the Sheeter's 375–1,500mm now also prices printed Random sheets past 489mm, ruling 114) | collect; then machine-specific fields (ruling 55) | Gaynor Morgan |
| R29 | Forward contracts in €: price-hold period and currency of record (Woodland 5th contract, delivery 5 Jul 2027 at a fixed € price) | policy needed before quoting forward contracts | Sharon / Seth |
| R30 | Sales history import: Sage export fields and refresh cadence; Sage stock codes ↔ Access product codes ↔ Oracle products; credit linking; € invoices vs the GBP of record; FY Dec–Nov. Interim: Seth uploads Excel / Access / Sage files until Oracle is live | define the import contract and mapping; build the upload pipeline (ruling 67) | Seth (Lewys for Sage) |
| R31 | Zhens: how many (Seth thinks 15), each one's type; do SP / TP mean standard pot / twist pot, and what do the 13 / 15 in ZHEN-SP-15 / TP-15 / TP-13 mean; are SP and TP tools interchangeable or fixed to a machine type; what MUF01 / MUF01-S / MUF01-L are; the operators-per-Zhen standard for quoting (**set at 5, Seth 10 Nov 2026 — ruling 91**; whether it varies by job still open); how jobs are allocated across Zhens today | record each Zhen as a machine (ruling 70); set the crew-ratio standard; twist-pot product attribute | Julian Collis / Hannah (facts); Seth + Lewys (ratio) |
| R32 | Round-case slit width: the sandbox slits the mother into as many lanes as fit the blank with no spare (25×19, 69mm blank, 1,050 → 15 × 70mm), but every 25×19 ever run from a 1,050 reel was 75mm (8 products, ~590 orders); a 2–4mm minimum spare predicts 511 of 675 single-head round cases (491 today); 75 vs 70 = +7% paper | decide a minimum spare (3mm proposed, `ROUND_SLIT_MIN_SPARE_MM`) or exact blank width; measure on the shop floor | Seth + Lewys (Julian Collis) |
| R33 | 3PL collections: trunking priced at £150 ÷ 26 pallets assuming full artics; part loads raise the cost per pallet | how full collections really run **ANSWERED 10 Nov (David Watkins): £150 flat however full; October 2026 averaged 19.4 a load → 19 (ruling 92).** Still open: Seth to confirm the 19; re-measure from the 3PL receipts periodically | Seth (David Watkins for data) |
| R34 | 51×38 single-head (1-5REEL) vs twin-head (8/10REEL) die: customers' notes say 1RF/2RF make a different-size case | how different, and which customers care; then die-level size records | Julian Collis |
| R35 | Despatch point: many pallets the 3PL collects leave the same or next day; despatching those from Chevler would save storage + RH&D and perhaps a weekly collection (David Watkins's suggestion, 10 Nov 2026) | decide whether to route same/next-day pallets direct; the fulfilment model supports both (ruling 93) | Seth (with Sharon / Hannah) |
| R36 | Sales invoices vs orders: Sage invoice lines are deliveries, so a call-off contract shows each drop at the contract price and order size is unknown | Link invoices to sales orders (order reference on the feed) so the price steer can use real order sizes | Sage feed design; the sandbox groups one buyer at one price as an agreement meanwhile (11 Nov 2026) |
| R37 | Paper supply changes (11 Nov 2026 supply call): Meat-Saver moves from 65gsm to 63gsm; new mill reels coming at 1,000 / 1,050 / 500mm (and 1,200) | material records once the stock codes exist; re-run the sheet reel ranking (ruling 104) and the case reel table (ruling 99) for the papers affected | Seth / purchasing |
| R38 | Printing a bought slit reel: can a 285mm × 4,000m slit reel (106162, £2.39/kg) be printed on the Narrow Reeler? Route candidacy for printed work takes mill reels only, so a printed 3-up 9REEL job is costed from a 516 with 44.8% offcut (or the 1,140 on the Wide Reeler, 4 × 285mm, £1,220 cylinder) | confirm; if yes, slit reels become candidates for printed routes | Lewys (12 Nov 2026) |
| R39 | 2026-27 cost model gaps: work centres it doesn't cover (ECLAR, MUF01*, cups, VP6-H, BENCH / INTLV / JOGER, S&H01, B&F01; Vac Wrap has no sandbox work centre); whether the Chevlers / Calmu / Vac Wrap / VP16 rows are cells (ruling 111); RF8 listed as Planned Installation though 8RF was dismantled; Slitter / Sheeter / Reel-Sheet £/kg need the tonnage through each machine (in Access) or time-based costing; slitter speed and warm-up/cool-down (Ivion) | asked 12 Nov 2026 (review page) | Lewys / Seth |
| R40 | Reel-Sheet maximum web: 516mm (Stuart, 19 Nov) vs 526mm (estimators; Access 526 × 489 registered 65gsm GR jobs) | settle before width rules port **RESOLVED 2 Dec 2026: 525mm (Seth, ruling 132)** | Seth + Lewys / production |
| R41 | Jogger on Calvi routes (Access lists it, e.g. 84,000/hr): cost it or not; registration set-up / speed penalty (Elliott) | collect | Seth + Lewys, Elliott |
| R42 | Make-ready hours unmeasured (Reel-Sheet 2 h, Sheeter 2 h, Wide press 3 h) and the Slitter's average (not rated) speed — short-run prices sensitive | measure | production (Hannah / Eifion) |
| R43 | PlasPac full-load quote history by area (no rate card exists — each load quoted on the day; BD: £725 Apr 2026, £750 Sept 2026) and whether part loads (12–20 pallets) are quoted | collect | Sharon / David Watkins |
| R44 | Access pack quantity vs carton BOM disagree (WNJP60 22,680 vs 16,000) — sweep every product | reconcile at extract | production |
| R45 | Brim width per brim-case die; measured reel yield per works order | collect / measure | production |
| R46 | Reel Fed MOQ "full set" definition | decide | Seth + Lewys |
| R47 | 10REEL / 11REEL die-change (set-up) times — none on file | set | Seth + Lewys |
| R48 | Reel-Sheet gears (cylinder repeats): which exist — 354 confirmed, 348 probable — vs the estimators' cut-length lists (Random 197–489, Registered 305 / 425 / 489) | confirm on the shop floor | Elliott |
| R49 | Main pallet builds for the common sheet / disc / liner sizes (Access carton builds for ~1,200 of ~4,600 Main-type products; 219 × 174 none) | confirm with production; record as packing standards | Seth / Hannah |
| R50 | Which Main products go via the 3PL and which ship direct from Hengoed (Ecoluxe printed sheets confirmed direct) | decide | Seth / Sharon |
| R51 | PlasPac delivery card ends 31 Dec 2026; quarter / half pallet weight and height limits still assumed 25% / 50% of a pallet (heavier for paper) | get the 2027 card and the limits | Sharon / David Watkins |

## 5. What migrates from where

**From the sandbox** (patterns + data, largely portable TypeScript):
engine maths and the golden-fixture discipline (as regression oracles); `production-rules` +
`estimate-checks` (the checks and guides); delivery/Incoterms/export-VAT/live-FX;
`quote-figures` invariants; blueprint internal PDFs + customer PDFs; audited params stores with
what-changed history; saved products (status/history/facets/filters; spec-only + optional code
since 13 Oct); the S8 extracts and extraction scripts — die register, punch dies, and the
similar-products set enriched 13 Oct with each product's BOM material (type/colour/gsm, slit
width, reel length, QPA, waste), its mother reel + stock-file liveness + today's live mill reel,
last order + order count, and routing semantics (run factor in 1,000s/hr; cycles = output ÷ 60 ÷
nest); weights. **Added 14 Oct:** `access-product-map.ts` (Access product → quote inputs as a
Draft, with notes), `route-move.ts` (machine → route; product vs route inputs), the staggered-head
and oblong-slit rules in `estimate-checks.ts` / `production-rules.ts` (`reelHeads`,
`OBLONG_SLIT_MIN_SPARE_MM`), `quote-workings-screen.ts` (the screen-order internal blueprint), and
the extract's new fields — `carton` + pallet build, `packQty`, `material.printType`,
`material.motherCode`, `orderNotes`. **Added 23–26 Oct:** `tools-filter.ts` (Tools list filtering incl. a
missing-data enrichment worklist), `tools-import.ts` (merge a low-confidence die list without duplicating
covered sizes; report probable second dies), the reference-tool gate in `findDieMatches` and the
`die-reference` / `machine-decommissioned` checks, `DECOMMISSIONED_MACHINES`, the S9 extract
(`crimped-catalogue.json` + its script), and the workbook-attribution method (baseline → current one
change at a time, deltas summing exactly) as the shape for parallel-running drift explanations.
**Added 27 Oct:** `slitLayout` + `lowerWasteRoutes` and the `mother-offcut` / `offcut-route` checks
(`estimate-checks.ts`), `SLIT_OVERWIDTH_TOLERANCE_MM` / `OFFCUT_FLAG_PCT` / `REEL_FORMER`
(`production-rules.ts`), the offcut build-up line + stock-line pricing in `engines/cases/shared.ts`
(maths only — Oracle's engine owns its own), and `cases-material-lines.ts` (stock-line labels,
first-match vs pinned resolution, mill-reel → mother width). Also 27 Oct: `packing-suggest.ts` (`suggestPacking`,
`validatePackingStandards`), `packingMachineGroup` + `PACKING_AUTOFILL_MIN`, the certainty-level
functions in `estimate-checks.ts`, and `CertaintyBadge` (ui-kit) as the shape of a certainty display. Also 27 Oct: `print-route.ts`
(`printRouteOptions`, `comparePrintRoutes`, `allInColumns`, `currentPrintRoute`), the narrow-reeler rules
in `production-rules.ts`, and the engine's `pressWebMm` / `preSlit`. Also: `route-optimiser.ts` (`routeCandidates`,
`historicWeb`, `currentRoute`) and `standardCycle(prim, params, inputs)` / `reelBandCap`. Also 28 Oct: `origination.ts` (`PRESS_PLATES`, `defaultPlate`, `plateCostPerColour`, `normaliseOrigination`). **Added 9–10 Nov:** `SAME_PAPER_WEIGHT_GSM` / `samePaperWeight` (`production-rules.ts`); `suggestPacking(…).pallet` (`packing-suggest.ts`) and `accessPalletBuild` (`access-product-map.ts`); `billedStorageWeeks` / `trunkingPerPallet` and the policy fields `storageBilling`, `trunkingPerCollection`, `palletsPerCollection` (`fulfilment.ts`, `plaspac-rates-seed.ts`); `sizeHistoryByMachine` (`route-optimiser.ts`); `rankSimilarProducts` (`similar-products-ref.ts`); `routeDetail` (`print-route.ts`). Also 10 Nov (late): `deliveriesCovered` (quote-pdf.ts), `originationForPrintType` (print-route.ts), `corroborate` (packing-suggest.ts), `SPEED_NEAR_WEIGHT_GSM` / `size-far-weight` (speed-history.ts), `machineNoteWarnings` + `routeForLockedStock` (route-optimiser.ts), `reelWidthSteer` (estimate-checks.ts). Also 10 Nov (evening): seed `palletsPerCollection` 19 (`plaspac-rates-seed.ts`); the quote-options pattern in `cases-estimator-app.jsx` (UI, not ported code — read it as behaviour): `optionDiffs` as the field list of a "differs from" display and `CompareCard` as the shape of an options comparison. Also 10 Nov: `speed-history.ts` (`speedHistoryMap`) with `standardCycle` / `speedHistoryFor` / `speedHistoryKey` / `speedGuide` (`estimate-checks.ts`) and `SPEED_HISTORY_AUTO_MIN` / `SPEED_SUGGEST_MIN` / `SPEED_TOLERANCE`. **Added 3–4 Nov:** `caseFlatBlank`, `blanksPerSheet` / `staggeredPerSheet` (gap + edge margin), `blankGapFor` (punch settings) in `estimate-checks.ts`; `sheet-route.ts` (`sheetCandidates` — the sheet size recommender, `sheetOrigination`); `REEL_SHEET_MAX/MIN_WEB_MM`, `SHEETER_MIN/MAX_WIDTH_MM`, `MACHINE_SUCCESSOR`, `PROVEN_RUN_MAX_AGE_YEARS` (`production-rules.ts`); `provenMachine` + `pickRoutes(…, {proven, jobMachine})` (`route-optimiser.ts`); work-centre fields `blankGapMm` / min gap / max sheet / sheets per cut and the PUNCH-CLICK row; Reel-Sheet cut lengths in Cases params; `sellingMargins` / `quoteBreak` with an at-cost £ (`quote-figures.ts`). **Added 12 Nov:** `main-material-lines.ts` (`mainPaperOptions`, `mainMillReels`, `defaultReelForPaper` — paper from mill reels only); `sheet-size-alternatives.ts` (`bestSheetLayout`, `sheetSizeAlternatives` with `topPick` rule, `SIZE_ALT_*`); `optimiseMaterial(…, {reelsOnly, perStock})` (every mill reel at its cheapest cut); the `stocked-sheet` check (`estimate-checks.ts`); the Main quote-options pattern (`MainCompareCard`, `mainOptionDiffs` — UI, read as behaviour); `docs/sources/2026-11-12-lewys-main-sheet-estimator-transcript.txt` and the pinned parity point in `server/main-sheets.test.ts`. **Added 17 Nov:** `accessDieFit` / `accessRunNoOut` (`access-product-map.ts` — pieces per stroke for converting Access run factors, ruling 116) and the mill-reel kg-QPA extract rule (ruling 117), acceptance `server/access-die-heads.test.ts`; `UNPRINTABLE_PAPER` + the `unprintable-paper` check (→ a material flag, ruling 115); `sheeterCutsRandom` in `engines/main/shared.ts` (read as a rule) with `engines/main/long-random-repeat.test.ts` as the regression point. **Added 17 Nov (afternoon):** `MAIN_PLATE_PRESS` / `mainPrintPress` / `mainPlateCount` (`origination.ts`), `amortisedOrigination` and the at-cost step in `engines/main/*` (read as a rule; `engines/main/origination.test.ts` is the regression point), `mainOriginationChecks` (`estimate-checks.ts`, incl. `origination-press`) (ruling 120). **Added 19 Nov:** `isRegistered` / `registeredCuts` / `REGISTERED_*` (`production-rules.ts`), the registered branch of `sheetCandidates` and `provenMachine` registered mode, `minOrderChecks` (`estimate-checks.ts`), `shared-params-store.ts` / `shared-machines.ts` as the shape of one rate table (rulings 121–124); regression points `server/registered-print.test.ts`, `server/shared-params.test.ts`. **Added 1 Dec:** `fullLoadFor` / `consignmentWithTrucks` / `consignmentLabel` and the policy fields `palletsPerTruck`, `fullLoads`, `truckCardPallets` (`fulfilment.ts`, `plaspac-rates-seed.ts`); the `pallet-carton` and `delivery-same-band` checks (`estimate-checks.ts`) (rulings 126–127); regression point `server/fulfilment.test.ts`. Also 2 Dec: `slitLanesFor` / `slitLanesText` / `mainAcrossMm` (`estimate-checks.ts`, the slit-web rule); `main-structure-routing.ts` (`mainStructureRouting`, `mainMakeReadyRates`, `SRImposition`) and `sr-ui.jsx` (`ImpositionView`) as the shape of the imposition + paper-allocation view; `main-fulfilment.ts` (`mainFulfilmentInputs`, `applyFulfilmentToMainInputs`, `mainDeliveryColumns`, `mainPalletSuggestion`) and `fulfilmentChecks`; the cut allowance in `candidateCutLengths(…, marginMm)` (maths only); seed Reel-Sheet 275–525mm; `main-packing.ts` (`mainPackingParts`, `mainPackingOnQuote`, `mainCustomerPackingLine`) and `mainPackSuggestion` / `historyLeader` (`main-fulfilment.ts`).

**From ERP v1**: the schema designs (§4); route candidacy + comparison + override recording;
confidence/calibration; the permissions model; the pricing-brief machinery (designed-for);
the harvest datasets; the docs corpus as requirements (gap list, platform report).

**From the Drive/Access sources**: S21, Lewys's 2026-27 cost model (ruling 109; supersedes S7, the 25-26 model, once open decision 9 is settled) as the rate truth, with the sandbox's `scripts/cost-model-26-27-remodel.py` as the reference calculation; Manufacturing.accdb via the
extraction scripts for refreshes.

## 6. Parity & cutover

1. Engine built family-by-family with its divergence table against the sandbox oracle.
2. **Parallel running**: real quotes priced in both systems; the Oracle quote shows the legacy
   figure alongside (the sandbox's comparison-toggle pattern) until the family is signed off.
3. Cutover order (proposed, §7 to confirm): Cases/Wraps → Main (sheets/reels/discs/liners) →
   Printed Sheets spec-first → **Ecoluxe last** (it stays live and untouched throughout).
4. Acceptance: ERP v1's six quoting gaps (as the checklist), reconciliation with the pricing-brief
   Phase-1 workbook, and a per-family acceptance pass (fresh jobs priced in both, divergence
   explained and approved).

## 7. Open decisions for Seth's review

1. Cutover order above — confirm or reorder.
2. Rate sign-off sequencing (which of R1–R12 gate which family).
3. Sandbox feature-freeze timing (proposal: freeze at Oracle Phase-1 start except bug fixes and
   data corrections).
4. Pilot families for parallel running (v1's pricing brief wants four, one containing EH400).
5. Stack confirmation for Oracle (proposal in harvest report §5: keep v1's Express/TS + Postgres +
   React/Vite, add a test runner from day 0).
6. Whether the pricing-structure workstream (list prices/tiers/approvals) builds in Oracle stage 1
   or stage 1.5 (proposal: schema designed-for now, built after quoting parallel-runs cleanly).
7. **Hosting** (Seth, 26 Oct + 6 Nov 2026): cloud, on-premises or hybrid — decide before any code.
   The requirement is fixed by ruling 69: usable on site with no internet, ≤ 2 hours of work lost
   (target minutes), restore-tested backups off site. Proposal to test in `/grill-me`: a hybrid —
   the primary server on the factory network, streaming replication to a cloud replica that also
   serves off-site access and holds the off-site backups.
8. **Small printed orders and a minimum order value** (Seth + Lewys; Stuart's practice via Seth, 12 Nov 2026 — sandbox production-knowledge §43): "for a small order of 100k, it would go through 5REEL", and the NP is bumped "to make the min order of £1k" (CHV-2611-0190: 5REEL, NP 40%, £1,018). Decide (a) a machine preference by order size within a group of machines that share a die — and the cut-off; (b) whether a minimum order value is policy, what it includes (origination? delivery?) and per order or per delivery — Oracle shows it as an advisory with the margin needed, never a silent price change; (c) proven by the die rather than the exact machine, after Julian's answer on RF1–5 dies (ruling 107).
9. **The 2026-27 rate basis** (Seth + Lewys, agenda in the sandbox review `docs/sources/2026-11-12-lewys-cost-rates-26-27-review.html`; ruling 109):
   - (a) which machines stay, and the headcount by grade × shift;
   - (b) recovery on O, P, or hours from the planned load (on timesheet hours RF5 is £80, RF9 £203, RF10 £45.50 and RF11 idle; idle capacity is still ruling 26);
   - (c) **efficiency counted once**: the workbook's labour £/hr includes ÷ 90% labour efficiency, and the engine also divides by measured per-machine efficiency. Per attended hour: G3 £18.48 / £20.76, G1 £19.62 / £24.74, Print £26.10 / £28.90, Slitter £24.38 / £29.75 (Lewys, 15 Oct: "one efficiency");
   - (d) one rate per work centre: a shift mix weighted by staffed hours, or days only;
   - (e) staffing pools: 4 printers modelled against 3 said on the call, no guillotine operator, and the sheeter in the Grade 1 pool, which drives Punch £62 / Sheeter £81 / Guillo £56;
   - (f) S&A 17% without MSP (budget £809,655 ÷ £4,758,042), or 15–15.5% with it, and carriage at 4.70% of sales against 4.5%.
