# Urolithin A

Gut-microbiome metabolite of dietary ellagitannins (pomegranate, walnuts, berries) that induces **mitophagy** — the selective clearance of damaged mitochondria. Sold as Mitopure; typical studied doses 500–1,000 mg/day. Accessible OTC with a clean short-term safety record, and unusually for this wiki it has **both** muscular-dystrophy preclinical data and human muscle-function RCT data. But see the calcium caveat below, which is disease-specific and important.

## Practical note: the metabotype problem

Only ~40% of people carry the gut bacteria needed to convert dietary ellagitannins into meaningful urolithin A. Eating pomegranate is therefore an unreliable delivery route; direct UA supplementation bypasses the microbiome lottery and gives consistent exposure.

## Mechanism

**Core action — mitophagy induction**, via several converging routes:
- **PINK1/Parkin pathway.** Damaged mitochondria stabilize PINK1 → recruits and phosphorylates Parkin → Parkin ubiquitinates mitochondrial proteins → docking sites for LC3 and the autophagosome. Recent work suggests UA **stabilizes PINK1** (via an Ambra1–LONP1 axis) rather than directly activating its kinase.
- **AMPK–ULK1** metabolic sensing — the general autophagy-initiation switch.
- **Transcriptional program** — PGC-1α, SIRT1, PPARβ/δ → mitochondrial biogenesis and improved fatty-acid oxidation.

Net effect is two-sided: remove broken mitochondria **and** build better ones. Human target engagement is confirmed — UA raised phospho-Parkin (Ser65) in human skeletal muscle biopsies.

### The calcium mechanism (Roussos et al., Autophagy 2025)

A mechanism paper that materially changes how UA should be viewed in this disease. The chain:

UA → **releases calcium from the ER** → enhanced lysosomal activity + **DRP-1/DRP1-mediated mitochondrial fission** → efficient mitophagy. In parallel the same calcium elevation activates **CAMK2D (CaMKII-δ)** and **SKN-1/Nrf2**, driving mitochondrial biogenesis. Both arms were required for the healthspan/lifespan benefit.

Decisive experiment: **calcium chelation (EGTA) abolished UA-induced mitophagy entirely**, along with its benefits to muscle function and lifespan. In mammalian cells UA likewise raised intracellular calcium, enhanced mitophagy and mitochondrial metabolism, and reduced stress-induced senescence — all calcium-dependently. Broader theme: UA reorganizes the mitochondria–ER–lysosome network with calcium as the messenger (ITPR/InsP3R, MCU, VDAC, MAMs).

*Evidence level: C. elegans plus mammalian cell lines (fibroblasts, HUVECs, MEFs). No mammalian muscle and no dystrophy model in this paper — the muscle-function endpoint was in worms.*

## Evidence in muscular dystrophy and humans

**Muscular dystrophy (DMD/mdx models)** — *Science Translational Medicine*, "Urolithin A improves muscle function by inducing mitophagy in muscular dystrophy":
- Rescued defective mitophagy in DMD worms, mdx mice, **and primary myoblasts from human DMD patients**.
- **Reduced fibrosis by 36% (heart) and 39% (diaphragm).**
- **Enhanced regeneration of muscle stem cells** from mdx mice.

**Human RCTs:**
- 4-month RCT, middle-aged adults: ~12% muscle strength improvement, better 6-minute walk distance and VO₂peak (peak power output — the primary endpoint — was not significantly improved), lower CRP and lower plasma acylcarnitines.
- MitoImmune (Nature Aging 2025), 1,000 mg × 28 days: improved CD8+ T-cell fatty-acid oxidation, more naive-like/less-exhausted CD8+ cells, no safety signals.
- 2025 systematic review: 3 RCTs, 174 participants, low risk of bias, well tolerated.

## Through the LGMD2B prism

Maps onto **two branches plus one parallel problem** of the [cascade](pathway-map-and-agent-ranking.md):

- **Branch 2 — mitochondrial dysfunction.** Direct hit. Calcium overload poisons mitochondria; UA clears the damaged ones and drives biogenesis. Note the complementarity with [SS-31](ss-31.md): SS-31 *repairs* dysfunctional mitochondria (cardiolipin stabilization), UA *removes and replaces* them — different strategies for the same branch.
- **Branch 4 — fibro-fatty replacement.** The 36–39% fibrosis reduction targets the road to the wheelchair, and UA is one of very few *accessible* agents with anti-fibrotic data in dystrophic muscle. See [antifibrotic-therapies](antifibrotic-therapies.md).
- **Satellite-cell exhaustion.** UA improved muscle stem cell regeneration and reduced senescence — plausibly because clearing damaged mitochondria restores stem-cell function.

Does **not** address dysferlin or restore the C2A buffer. It may reach the Ca²⁺ leak **indirectly** — better mitochondria buffer Ca²⁺ and make less ROS, hence less RyR1 nitrosylation — see the revised calcium section below and [dysferlin-and-lgmd2b](dysferlin-and-lgmd2b.md).

## ⚠️ The calcium collision — disease-specific caveat (revised 2026-11)

**UA works by *releasing calcium from the ER*. In skeletal muscle the SR *is* the ER.** Under the [leak-first model](dysferlin-and-lgmd2b.md) both sides of this argument got stronger.

**The concern is now more pointed.** The defect is no longer "bulk calcium overload" — it is **failure to buffer Ca²⁺ in a nanodomain**. The triad junction holds **less than one free Ca²⁺ ion at rest**; a single extra ion pushes local [Ca²⁺] above 1 µM, and ~40 RyR1 subunits sit there ready to amplify any increment via **CICR**. Adding an agent whose mechanism is ER Ca²⁺ release into a cell that has lost its fast local buffer (C2A) is a sharper objection than "the cell is already flooded."

**But the mitigating argument is also stronger**, on two counts:
1. **Wrong channel, wrong place.** UA's release is **IP3R-mediated and MAM-localized**. IP3R is **sparse in skeletal muscle relative to RyR1** and largely **perinuclear** — not at the triad junction. UA's calcium and the pathological leak are plausibly in different compartments.
2. **A credible indirect anti-leak route.** UA improves mitochondrial function → mitochondria **buffer Ca²⁺** and **generate less ROS** → **less RyR1 S-nitrosylation** → **less leak** → larger transients. Same chain as [SS-31](ss-31.md)'s, arrived at from a different direction. See [RyR1 leak and selective suppression](ryr1-leak-and-selective-suppression.md).

**Retained:** UA's calcium activates **CaMKII-δ and Nrf2** — adaptive signalling and the antioxidant program respectively (see [training-signal-and-drug-interference](training-signal-and-drug-interference.md)). And the reconciling principle still holds: a localized transient signalling flux is not the same event as chronic junctional leak. Different magnitude, location, kinetics.

**The dantrolene interaction no longer exists.** It was the main reason to defer UA — opposite directions on the same variable, never in the same phase. **Dantrolene has now been stopped** (see [dantrolene and vamorolone](dantrolene-and-vamorolone.md)), so that constraint is gone. **UA is now testable alone, with CK as the readout.**

## Benefits vs risks — summary

**Potential benefits:** targets the branch this patient demonstrably responds to; the only accessible agent hitting both the mitochondrial and fibrosis branches; human strength and 6MWT data (6MWT is directly comparable to the eculizumab case metric); OTC with no prescription needed; anti-inflammatory (CRP down) without steroid risk; supports satellite-cell regeneration.

**Risks / caveats:**
- **ER calcium release in a disease of failed nanodomain calcium buffering** (above) — introduce alone, with CK monitoring.
- ~~**Interaction with dantrolene**~~ — **resolved by circumstance: dantrolene has been stopped.** No longer a barrier to introducing UA.
- **mTORC1/anabolic conflict.** UA promotes autophagy/mitophagy partly via AMPK–ULK1; [tesamorelin](tesamorelin.md) and [leucine](leucine-and-mtorc1.md) exist to raise mTORC1, which *suppresses* autophagy. Time UA away from the anabolic window (e.g. UA morning, leucine around afternoon training, tesamorelin at night).
- **Myalgia** is a listed possibly-related mild adverse effect — genuinely confounding in a myopathy patient. If aches appear, check CK before attributing them to the disease.
- **No dysferlinopathy data.** All muscular-dystrophy evidence is DMD/mdx, and the two diseases diverge sharply elsewhere (steroids help DMD, harm dysferlinopathy; myostatin inhibition is far worse in dysferlin-null). DMD extrapolation is not automatic.
- **Long-term safety unestablished** — trials run weeks to 4 months. Otherwise clean: mild GI effects, no serious adverse events, no liver/kidney signal.
- *Theoretical:* excessive mitophagy removing functional mitochondria; no evidence at studied doses.
- Cost, for an indefinite branded supplement.

## Where it fits

On a risk-adjusted basis UA is a strong candidate — better evidence-to-accessibility ratio than most of the list (compare [SS-31](ss-31.md): investigational, costly, hard to source, mixed human trials). Ranked ~#5 in the [agent ranking](pathway-map-and-agent-ranking.md). Best characterised as **promising and accessible, with a disease-specific mechanistic question mark that must be tested empirically** — and testing is cheap: one agent, OTC, CK every 2–4 weeks plus functional tests.

Note: if the patient is *already* taking urolithin A alongside other mitochondrial agents, a stable CK on it is useful reassurance that the calcium elevation is not causing harm.

## Sources

- Roussos et al., "Urolithin A modulates inter-organellar communication via calcium-dependent mitophagy to promote healthy ageing," *Autophagy* 2025. PMID 40944367; DOI 10.1080/15548627.2025.2561073: https://pmc.ncbi.nlm.nih.gov/articles/PMC12758194/
- "Urolithin A improves muscle function by inducing mitophagy in muscular dystrophy," *Sci Transl Med*: https://www.science.org/doi/abs/10.1126/scitranslmed.abb0319
- Urolithin A improves muscle strength and exercise performance — RCT, *Cell Reports Medicine* 2022: https://www.cell.com/cell-reports-medicine/fulltext/S2666-3791(22)00158-6
- Effect of urolithin A on age-related immune decline (MitoImmune), *Nature Aging* 2025: https://www.nature.com/articles/s43587-025-00996-x
- Systematic review — UA on muscle strength, mass and physical performance (2025): https://www.medrxiv.org/content/10.1101/2025.07.10.25331277v1.full
- Impact of urolithin A on health, disease and aging (review): https://www.sciencedirect.com/science/article/pii/S1471491421001180

## Related

- [Mitochondrial + proteostasis adjuncts](mitochondrial-proteostasis-adjuncts.md), [SS-31](ss-31.md), [lgmd2b-mitochondrial-dysfunction](lgmd2b-mitochondrial-dysfunction.md)
- [Dantrolene and vamorolone](dantrolene-and-vamorolone.md) — the calcium interaction, now moot (dantrolene stopped)
- [RyR1 leak and selective suppression](ryr1-leak-and-selective-suppression.md) — the indirect anti-leak route
- [Leucine and mTORC1](leucine-and-mtorc1.md), [tesamorelin](tesamorelin.md) — the anabolic/autophagy timing conflict
- [Antifibrotic therapies](antifibrotic-therapies.md), [pathway map and agent ranking](pathway-map-and-agent-ranking.md)
