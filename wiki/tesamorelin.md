# Tesamorelin

Subcutaneous injection that stimulates the pituitary gland to release pulsatile growth hormone (GH). GH then acts along two arms.

## Visceral fat arm

- GH receptors are highly dense in visceral (abdominal) fat.
- Activates hormone-sensitive lipase (HSL).
- Breaks down stored triglycerides specifically in the belly.
- Result: selective visceral fat loss.

## Liver & muscle arm

- Stimulates liver to produce IGF-1 (insulin-like growth factor 1).
- IGF-1 is highly anabolic (muscle-building).
- Activates the PI3K/Akt/mTORC1 pathway in muscle cells.
- Result: muscle preservation and fatty liver clearance.

## Notes

The anabolic IGF-1/mTORC1 arm is the LGMD2B-relevant angle — muscle preservation in a wasting disease. No dysferlin restoration; see [dysferlin and LGMD2B](dysferlin-and-lgmd2b.md). Because it builds muscle via an endocrine signal rather than mechanical loading, it is a **membrane-respecting anabolic route** — unlike [myostatin inhibition](myostatin-inhibition-apitegromab.md), it has no dysferlin-specific harm signal.

Synergy note: tesamorelin supplies the **growth-factor arm** of mTORC1 activation (IGF-1 → PI3K/Akt → Rheb), while [leucine](leucine-and-mtorc1.md) supplies the **nutrient arm** — two different required inputs, hence genuinely complementary. That entry also covers the mTORC1/autophagy caution against sustained maximal anabolic signaling.

## ⚠️ The dysferlinopathy-specific objection — circulating IGF-1 may not reach the muscle receptor (added 2026-12-03)

**This is the most serious problem with tesamorelin in this disease, and it is about *efficacy*, not harm.**

**Demonbreun / McNally 2011.** Dysferlin-null myoblasts **mistraffic the IGF-1 receptor** — it is shunted into LAMP2-positive lysosomes and accumulates in enlarged aggregates instead of signalling from the membrane. Functionally: continuous systemic IGF-1 stimulation produced **no hypertrophy at all** in dysferlin-null muscle, while control muscle gained **~30% cross-sectional area**. The same aggregation appears in dysferlin-null *fibroblasts*, so this is not muscle-specific.

**Barton 2019 — the other half.** Muscle-specific IGF-1 (transgenic + postnatal AAV) produced hypertrophy in dysferlin-null mice **with specific force preserved**: "increased local IGF-1 promotes functional hypertrophy when dysferlin is absent." Note the baseline caveat — untreated *Dysf⁻/⁻* males showed a 30% specific-force deficit **only in the diaphragm**, not limb muscles, so the force-preservation result is most informative there. Male mice responded more robustly than females.

**The two are not contradictory — they separate the delivery route:**

| Route | Result in dysferlin-null muscle |
|---|---|
| **Circulating / systemic IGF-1** | No hypertrophy |
| **Local IGF-1** (transgene, AAV) | Functional hypertrophy, force preserved |

**Tesamorelin is entirely a circulating-IGF-1 drug** — pituitary GH → hepatic IGF-1 → bloodstream. That is precisely the route that failed. The route that worked is gene therapy, which is not available.

**Consequences for this entry:**
- The claim that tesamorelin has "no dysferlin-specific harm signal" is still true — but it is no longer the whole picture. There is now a dysferlin-specific **efficacy objection**, which is different and nearly as consequential.
- **It is a textbook [biomarker trap](pathway-map-and-agent-ranking.md).** Serum IGF-1 is tesamorelin's pharmacodynamic marker — and serum IGF-1 is exactly the number that can rise beautifully while the muscle receptor sits in a lysosome. Rising IGF-1 would prove the drug is working on the *pituitary*, and prove nothing about the muscle.
- **What survives:** the **intramuscular-fat** effect runs through GH's *direct lipolytic* action on adipocytes (HSL), not through the muscle IGF-1 receptor — so the trafficking defect does not block it. See below; this is now the strongest remaining rationale, and it was already the best one.
- **What weakens badly:** the anabolic case — the sole reason tesamorelin was ever framed as "the defensible anabolic route."

**Mechanistic coherence.** This fits the [leak-first model](dysferlin-and-lgmd2b.md) rather than contradicting it. Dysferlin is a **vesicle-trafficking** protein; a trafficking defect is the common thread between its role at the triad junction and a growth-factor receptor failing to reach the surface. One lesion, two consequences — not two unrelated findings.

**Open question for [Dr. Bloch's lab](../projects/patient-support/README.md):** does the IGF-1 receptor trafficking defect persist in *mature* fibres (the 2011 work was largely in myoblasts), and is it an argument for pairing C2A gene therapy with local IGF-1?

**Human precedent in the same direction:** recombinant IGF-1 (**Increlex/mecasermin**) was trialled in Duchenne — it increased growth but **did not improve muscle function**. A second case of the anabolic signal failing to convert.

## Evidence — muscle mass vs muscle strength (important distinction)

Verified 2026-07: the claim "builds muscle without mechanical loading" is **half right**. The endocrine (no-loading) part is sound. The *strength* part is not established.

**Supported — mass, area, and intramuscular fat:**
- Pooled Phase III trials (806 patients): reduced visceral fat, trunk fat, waist circumference and hepatic fat, with a **modest increase in lean body mass**.
- A focused muscle-composition study found tesamorelin **decreased intramuscular fat and increased muscle cross-sectional area and density** across several muscle groups.

**Not supported — strength:**
- Meta-analysis of 11 RCTs: GH administration significantly increases lean body mass **without changing muscle strength** vs placebo (no biceps or quadriceps strength gain).
- Part of the lean-mass gain may be **fluid retention** rather than true hypertrophy; GH systematic reviews report minimal performance benefit and possibly *impaired* exercise capacity.
- No tesamorelin or GH data in dysferlinopathy.

**Correct framing:** tesamorelin increases muscle mass/area without mechanical loading; translation into strength is unproven and the wider GH literature suggests it often does not occur on its own. An active trial ("tesamorelin as an adjunct to exercise for improving physical function") reflects that the field expects it to need **pairing with exercise** to move function — which supports using it alongside training rather than alone.

**Its strongest LGMD2B rationale is the intramuscular-fat effect**, not strength — and after the IGF-1 receptor finding above, arguably its *only* intact rationale: fat accumulating *inside* muscle is a hallmark of this disease (see [dantrolene-and-vamorolone](dantrolene-and-vamorolone.md) for the Duke finding and [disease-progression-natural-history](disease-progression-natural-history.md) for fat-fraction as the progression measure). An agent that reduces intramuscular fat while increasing muscle area attacks that signature directly.

**Why mass may not convert to strength — mechanisms** (fluid retention, non-contractile collagen, no neural adaptation, and the need for loading to *direct* the signal): see [training-signal-and-drug-interference](training-signal-and-drug-interference.md), which also covers the "pincer" risk when tesamorelin is paired with dantrolene.

**Watch the biomarker trap:** this is the same failure mode as dantrolene in this patient — a number improved (CPK −65%) without function improving. Primary endpoints should be **functional** (timed tests, dynamometry), not mass or CK alone. See [pathway-map-and-agent-ranking](pathway-map-and-agent-ranking.md).

## Timing and dosing

- **Dose in the evening, on an empty stomach.** The body's largest natural GH pulse occurs in early slow-wave sleep; tesamorelin (a GHRH analog) *amplifies the body's own pulse*, so bedtime dosing stacks the drug on top of the natural nocturnal surge. May also support sleep quality.
- **Empty stomach is essential:** food (insulin/glucose spike) blunts GH release. Take ~2–3 h after the last meal and avoid eating for a while after.
- **Adverse effects worth noting in a weak patient:** beyond the usual injection-site reactions, the label-level effects are **peripheral edema, arthralgia, myalgia, extremity pain and carpal tunnel syndrome**. Carpal tunnel matters specifically here — grip and upper-limb function are already compromised, and a compressive neuropathy would be easy to misread as disease progression. Most of these are GH fluid-retention effects and resolve on stopping.
- **Monitor morning fasting glucose / HbA1c and IGF-1.** GH is diabetogenic — a nightly pulse into an insulin-resistant / fatty-liver system needs watching (partly offset by tesamorelin's visceral-fat reduction).

## Related GHRH analogs — why tesamorelin is preferred

[CJC-1295](cjc-1295.md) (± DAC) hits the same node by the same mechanism but is unapproved, supplied only as a research chemical, and its development was halted in 2007 after a Phase 2 death (causality not established). The DAC form produces *continuous* rather than pulsatile GH, which raises the IGF-1 *number* more while raising skeletal-tissue IGF-1 signalling *less* — a biomarker trap — and is more diabetogenic. **Tesamorelin strictly dominates it**; evaluated and not pursued.

## Stacking with a GH secretagogue (ipamorelin)

Tesamorelin (GHRH-receptor "accelerator") and **ipamorelin** (a ghrelin/GHS-receptor secretagogue that also lifts the somatostatin "brake") push GH through **different pathways**, so together they produce a **supra-additive GH pulse** — the classic GHRH-analog + GHRP combination. Ipamorelin is the "clean" secretagogue (selective for GH; minimal cortisol/prolactin/hunger vs GHRP-6/-2), also dosed bedtime/fasted.

Caveats: ipamorelin **amplifies the same axis** rather than adding a new mechanism, so it also amplifies the downsides (glucose/insulin load, IGF-1, fluid retention); it is a research-grade, unapproved peptide (sourcing/purity risk) whereas tesamorelin is approved. Best treated as a **phase-two amplifier** — add deliberately, one variable at a time, only after the core plan's glucose/IGF-1/CK numbers are behaving — not a day-one ingredient. Note also that more GH/mTORC1 drive runs against the [autophagy caution](leucine-and-mtorc1.md).

## Sources

- Tesamorelin decreases muscle fat and increases muscle area in adults with HIV: https://www.sciencedirect.com/science/article/pii/S2260134124003049
- Body composition, hepatic fat, metabolic and safety outcomes of tesamorelin — meta-analysis of RCTs: https://www.sciencedirect.com/science/article/abs/pii/S1871403X26000025
- GH increases lean body mass without changing muscle strength — systematic review/meta-analysis: https://link.springer.com/article/10.1134/S0362119719030162
- Effects of growth hormone on athletic performance (Ann Intern Med systematic review): https://www.acpjournals.org/doi/10.7326/0003-4819-148-10-200805200-00215
- Tesamorelin as an adjunct to exercise for improving physical function (NCT06554717): https://clinicaltrials.gov/study/NCT06554717

**IGF-1 receptor trafficking / local vs systemic IGF-1 (added 2026-12-03):**

- Demonbreun AR et al., "Impaired muscle growth and response to insulin-like growth factor 1 in dysferlin-mediated muscular dystrophy," Hum Mol Genet 2011 (PMC3024047): https://pmc.ncbi.nlm.nih.gov/articles/PMC3024047/
- Barton ER et al., "Functional muscle hypertrophy by increased insulin-like growth factor 1 does not require dysferlin," Muscle Nerve 2019 (PMC6771521): https://pmc.ncbi.nlm.nih.gov/articles/PMC6771521/
- Demonbreun AR et al., "Myoferlin is required for insulin-like growth factor response and muscle growth" (PMC2845429): https://pmc.ncbi.nlm.nih.gov/articles/PMC2845429/
- Jain Foundation research notes — specific-force deficits in *Dysf⁻/⁻* mice are mainly diaphragmatic: https://www.jain-foundation.org/research/dysferlin-background/dysferlin-research-tips/

*Provenance note:* this section was prompted by a user-supplied review document (AI-generated, with fabricated-looking citation markers). **Both key claims were independently verified against the primary papers above.** The same document contained errors not carried into this entry: it defined LGMD2B as a membrane-repair defect (superseded — see [dysferlin-and-lgmd2b](dysferlin-and-lgmd2b.md)), claimed LGMD2B patients are often on steroids (steroids are **contraindicated** — see [treatment-cautions](treatment-cautions.md)), and devoted substantial space to growth-plate risks irrelevant to a 44-year-old.
