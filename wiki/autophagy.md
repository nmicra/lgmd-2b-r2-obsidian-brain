# Autophagy

The cell's recycling and quality-control system: damaged proteins, aggregates and whole organelles are engulfed in autophagosomes and delivered to lysosomes for degradation. **Mitophagy** is the selective form that removes damaged mitochondria.

This entry exists because autophagy is the axis on which several agents in this wiki *oppose each other* — and because the anabolic half of the protocol works by suppressing it.

## The control switch

| Signal | Effect on autophagy | Triggered by |
|---|---|---|
| **mTORC1 active** | **suppressed** (phosphorylates and inhibits ULK1; blocks TFEB) | amino acids/leucine, IGF-1/insulin, energy surplus |
| **AMPK active** | **promoted** (phosphorylates ULK1 directly; inhibits mTORC1) | energy deficit, fasting, exercise |

Key molecular markers: **ULK1** (initiation kinase), **Beclin1**, **LC3-II** (lipidated, marks autophagosomes), **p62/SQSTM1** (cargo adaptor — accumulates when autophagy is blocked), **TFEB** (master regulator of lysosomal biogenesis). See [leucine and mTORC1](leucine-and-mtorc1.md) for the mTORC1 side.

**Flux ≠ autophagosome count.** LC3-II can rise either because autophagosomes are being *made* faster or because they are not being *cleared*. Interpreting any autophagy finding requires knowing which — this matters for reading the dantrolene result below.

## Why it matters in skeletal muscle

Muscle fibers are **post-mitotic and long-lived** — they cannot dilute accumulated damage by dividing, so they depend on autophagy to stay functional.

**Both extremes are harmful, and this is the part usually missed:**
- **Too little** → damaged mitochondria, ubiquitinated protein aggregates and inclusion bodies accumulate. Sustained mTORC1 activation in muscle blocks autophagy and causes a **severe late-onset myopathy**.
- **Too much** → FOXO3-driven autophagy is part of the **muscle atrophy** program; excessive degradation wastes muscle.

So the goal is **balance and timing, not maximization.** "Autophagy good" is too crude a rule.

## Why it matters in LGMD2B specifically

1. **Clearing damaged mitochondria.** Calcium overload poisons mitochondria (branch 2 of the [cascade](pathway-map-and-agent-ranking.md)); mitophagy is how they get removed. This is the most robust rationale here.
2. **Limiting inflammation.** Autophagy restrains NLRP3 inflammasome activation and reduces release of mitochondrial DAMPs (mtDNA, formyl peptides) that drive the inflammatory branch. See [lgmd2b-inflammation](lgmd2b-inflammation.md).
3. **Lysosomes participate in membrane repair.** Ca²⁺-dependent lysosomal exocytosis contributes vesicle membrane to sarcolemmal resealing — the same broad machinery [dysferlin](dysferlin-and-lgmd2b.md) coordinates. Healthy lysosomal function is therefore not purely a housekeeping concern.
4. **Clearing mutant dysferlin aggregates.** Misfolded dysferlin aggregates in the ER, and autophagy/lysosome serves as an alternative to the proteasome for degrading it; blocking autophagy (Atg5 deficiency) worsens aggregation and phenotype.
   - **Genotype caveat:** this rationale applies mainly to **missense** mutations that produce misfolded protein. With a **frameshift/null genotype (927delG)** little or no dysferlin protein is made, so this specific argument is weak for this patient — see [genotype-and-precision-therapy](genotype-and-precision-therapy.md). Points 1–3 still apply.

**Evidence honesty:** there is no autophagy trial in dysferlinopathy. The case rests on the Atg5/aggregation finding, the DMD data (mTORC1 is elevated in dystrophic muscle and rapamycin improved strength *autophagy-dependently*), and general muscle biology.

## Agents that promote autophagy

| Agent | Route | Notes |
|---|---|---|
| [Urolithin A](urolithin-a.md) | PINK1/Parkin stabilization; AMPK–ULK1; ER-calcium → DRP1 fission | The flagship **mitophagy** inducer. **Calcium-dependent** → collides with dantrolene |
| [Dantrolene](dantrolene-and-vamorolone.md) | ↑ autophagic **flux** at the lysosomal level | Notable: does this with **mTOR and AMPK unaltered** — autophagy benefit *without* the anabolic cost |
| [Metformin](metformin.md) | AMPK → mTORC1 inhibition → ULK1 | Effective but suppresses the anabolic arm and drains this patient |
| [MOTS-c](mots-c.md) | AMPK activation | Same axis as metformin; competes with the anabolic arm |
| [Shilajit](shilajit.md) (fulvic acid) | AMPK modulation | Milder |
| [GHK-Cu](ghk-cu.md) | proteasome activation + selective autophagy/mitophagy | Part of its multi-pathway profile |
| [TUDCA](mitochondrial-proteostasis-adjuncts.md) | reduces ER stress, supports protein folding | Supports proteostasis rather than inducing autophagy directly |
| [NAD⁺ precursors](mitochondrial-proteostasis-adjuncts.md) | sirtuin/mitophagy support | Mild |
| **Exercise** | AMPK, energy deficit | Potent physiological inducer — see [exercise-and-training](exercise-and-training.md) |
| **Overnight fast** | absence of nutrient mTORC1 signal | The cheapest and most controllable lever |

Note [SS-31](ss-31.md) is *not* an autophagy inducer — it **repairs** dysfunctional mitochondria (cardiolipin stabilization) rather than removing them. It and urolithin A are complementary strategies for the same branch: repair vs. remove.

## Agents that suppress autophagy (the collisions)

All work by driving **mTORC1**:

| Agent | Route | Consequence |
|---|---|---|
| [Leucine / EAAs](leucine-and-mtorc1.md) | nutrient arm (Sestrin2/GATOR2/Rag) | Suppresses autophagy while active — hence "pulse, don't saturate" |
| [Tesamorelin](tesamorelin.md) | GH → IGF-1 → Akt → TSC → Rheb (growth-factor arm) | Same suppression, via the other required input |
| Ipamorelin | amplifies the GH pulse | More mTORC1 drive, not less — an argument against front-loading it |
| Pre-sleep protein/casein | extends nutrient signalling overnight | Closes the overnight fasting window |

Minor and theoretical: [creatine](creatine.md)'s cell volumization is a mildly anti-proteolytic signal (cell swelling inhibits autophagic proteolysis in other tissues). Not established in muscle at supplement doses, and creatine does **not** act on mTORC1 — noted for completeness only.

## The central tension, and how to resolve it

The protocol needs **both**: mTORC1 **on** to build muscle, and mTORC1 **off** for quality control. These are mutually exclusive *at any given moment* — but not across a day.

**Resolve it temporally, not by choosing:**
- **mTORC1-high window** — around training: protein + leucine (+ creatine). Build.
- **mTORC1-low window** — overnight fast and the gaps between doses. Clean.
- **Avoid** continuous elevation: all-day leucine sipping, pre-sleep protein *and* morning protein *and* evening GH drive, or maximizing every anabolic agent simultaneously.

Practical consequence for scheduling: leucine and protein cluster in the afternoon training window; the overnight fast is protected; and agents that induce autophagy (e.g. urolithin A if used) sit in the morning, away from the anabolic block.

## Measurement caveat

Autophagy cannot be measured clinically without a biopsy (LC3-II, p62). There is no blood test. So this axis is **managed by reasoning and scheduling, not by monitoring** — which is a reason to be conservative rather than aggressive in either direction.

## Related

- [Leucine and mTORC1](leucine-and-mtorc1.md) — the suppression side, and the mTOR/mTORC1/mTORC2 terminology
- [Urolithin A](urolithin-a.md) — the main induction agent, and its calcium caveat
- [Mitochondrial + proteostasis adjuncts](mitochondrial-proteostasis-adjuncts.md), [lgmd2b-mitochondrial-dysfunction](lgmd2b-mitochondrial-dysfunction.md)
- [Dantrolene and vamorolone](dantrolene-and-vamorolone.md) — flux increase without mTORC1 cost
- [Training signal and drug interference](training-signal-and-drug-interference.md), [pathway map and agent ranking](pathway-map-and-agent-ranking.md)
