# How Training Signals Growth — and How Dantrolene/Tesamorelin Interfere

Mechanistic analysis of why a dantrolene + tesamorelin + training stack can fail on strength even when both drugs "work." Reasoning from established muscle physiology plus this patient's CPK dose-response curve — **not** from dysferlinopathy trials; the combination is untested. See [dantrolene-and-vamorolone](dantrolene-and-vamorolone.md), [tesamorelin](tesamorelin.md), [exercise-and-training](exercise-and-training.md).

## Normal growth signaling — two parallel arms

**Mechanical arm.** Tension is sensed directly (integrins/FAK, titin strain, phospholipase D → phosphatidic acid) and activates mTORC1 independently of hormones. Critically, **this signal scales with the tension actually generated** — more force, more signal.

**Calcium arm.** The action potential triggers RyR1 to release Ca²⁺ from the SR. That Ca²⁺ does *two* jobs:
- Binds troponin C → cross-bridge formation → the contraction itself.
- Acts as a second messenger driving adaptation:
  - Ca²⁺/calmodulin → **calcineurin** → dephosphorylates **NFAT** → nuclear translocation → growth and fiber-type gene programs.
  - Ca²⁺/calmodulin → **CaMKII** → HDAC phosphorylation (freeing MEF2) and **PGC-1α** activation → mitochondrial biogenesis and oxidative adaptation.
  - Ca²⁺ is required for **satellite-cell fusion** (adding myonuclei).

Calcium is therefore simultaneously the contraction trigger *and* a major transcriptional adaptation signal. That dual role is the problem.

## Dantrolene: a double hit, not one

Dantrolene reduces RyR1 channel gating and **open-state dwell time**, so less Ca²⁺ reaches the cytosol per contraction.

1. **Less force → less mechanical signal.** Fewer Ca²⁺ ions on troponin C → fewer active cross-bridges → lower peak tension. Because the mechanical arm scales with tension, the same exercise delivers a **genuinely smaller anabolic stimulus** — not merely a subjective feeling of weakness. (This force reduction *is* dantrolene's therapeutic effect as a spasticity drug; the same pharmacology that reduces the leak relaxes muscle.)
2. **Less Ca²⁺ signaling → less transcriptional adaptation.** Smaller transients mean less calcineurin/NFAT and CaMKII/PGC-1α activation, and potentially impaired satellite-cell fusion — so the stimulus that does get through produces a weaker gene-expression response.

Net: dantrolene may make loading **safe** while making the same loading **less productive**.

### What dantrolene does NOT do: suppress mTORC1

Important refinement — dantrolene and [metformin](metformin.md) are **not** analogous on the anabolic axis:

| | Metformin | Dantrolene |
|---|---|---|
| Route | Complex I inhibition → ↑AMP/ATP → **AMPK** → phosphorylates TSC2 + Raptor | RyR1 inhibition → less SR Ca²⁺ release |
| Effect on mTORC1 | **direct inhibition** at the node | **unaltered** (measured) |
| Effect on AMPK | strong activation | unaltered |
| How it blunts training | suppresses the anabolic signalling node itself | reduces force (less mechanotransduction) + reduces calcineurin/NFAT and CaMKII signalling |

In the study where it was tested, dantrolene reduced LC3-II via **increased autophagosome turnover**, with the early induction markers **Beclin1, mTOR and AMPK activity unaltered** — i.e. it raised autophagic flux at the **lysosomal** level without touching the mTORC1/AMPK switch.

*Nuance:* Ca²⁺/calmodulin is an mTORC1-**activating** input (CaM binding TSC2; Ca²⁺/CaM activating hVps34; lysosomal Ca²⁺ promoting CaM–mTOR association), so lowering calcium could in principle mildly reduce mTORC1 activation *capacity*. But measured mTOR activity was unaltered, so this appears minor at therapeutic doses. Note also that the "less Ca²⁺ → less CaMKKβ → less AMPK → more mTORC1" route does **not** apply in skeletal muscle: CaMKK2 is essentially undetectable there and is not the upstream AMPK regulator in muscle.

**Why this matters practically — good news.** Metformin fights [tesamorelin](tesamorelin.md) and [leucine](leucine-and-mtorc1.md) head-on at the same molecular node. Dantrolene leaves the mTORC1 pathway intact, so **both the growth-factor arm (IGF-1 → Akt → Rheb) and the nutrient arm (leucine → Sestrin2/GATOR2/Rag) still work at full strength on dantrolene.** What dantrolene reduces is the *mechanical* input plus the parallel calcineurin/CaMKII pathways. So on dantrolene: lean on the pharmacological/nutritional mTORC1 arms (unimpaired) and on tension-maximizing isometrics (to partially rescue the mechanical arm). Dantrolene is a considerably better partner for an anabolic stack than metformin.

**Protein-balance ledger:** dantrolene reduces calpain-mediated proteolysis (anti-catabolic) *without* suppressing synthesis signalling. Metformin does the opposite on both counts. **Bonus:** dantrolene raised autophagic flux *without* suppressing mTORC1 — the combination the leucine/mTORC1 tension otherwise makes hard to obtain, and autophagy appears protective in dysferlinopathy. (Flux finding comes from an RyR/autophagy neurodegeneration context, not dystrophic muscle — extrapolated.)

## Why a low dose may still thread the needle

The hope rests on pathological leak and physiological release being different events:

| | Pathological leak | Physiological release |
|---|---|---|
| Timing | chronic, resting/diastolic | brief spike during contraction |
| Amplitude | low-level, continuous | high, transient |
| Trigger | spontaneous, stochastic | voltage-sensor (DHPR) coupling — strong, large safety margin |
| Kinetics | prolonged/aberrant openings | rapid open-close, fast SERCA reuptake |

Because dantrolene specifically shortens **open-state dwell time**, it should preferentially clip prolonged aberrant openings over briefly-but-powerfully triggered physiological release. Partial RyR1 inhibition can thus reduce chronic leak while strongly-triggered contraction still fires — attenuated, but firing.

**Two differently-shaped dose curves (from this patient's own data).** Protection **saturates early**: 50 mg gave a 41% CPK drop; 100→150 mg bought progressively less. Force-damping presumably keeps scaling with receptor occupancy — and 150 mg is where he felt weak. If protection plateaus while weakness climbs, the best **protection-per-unit-weakness** sits at the bottom of the dose range. Hence: restart at low dose, not where he left off.

## Tesamorelin: why mass gain may not become strength

> ⚠️ **Prior problem, added 2026-12:** the four mechanisms below assume the IGF-1 signal *reaches* the muscle. In dysferlin-null muscle it may not — the **IGF-1 receptor is mistrafficked into lysosomes**, and systemic IGF-1 produced **no hypertrophy at all** (while local IGF-1 did). So in this disease the question may not be "will mass convert to strength" but "will there be mass." See [tesamorelin](tesamorelin.md). The mechanisms below remain the correct analysis *if* hypertrophy occurs; this section is now downstream of an unresolved upstream doubt.

Four mechanisms explain the documented GH mass/strength dissociation (see [tesamorelin](tesamorelin.md) for the trial evidence):

- **Fluid retention.** GH causes sodium/water retention; DXA/bioimpedance "lean body mass" includes water, so part of the gain is not contractile tissue. Probably the largest contributor.
- **Non-contractile protein.** GH/IGF-1 potently stimulates collagen and connective-tissue synthesis — mass without force-generating capacity.
- **No neural adaptation.** Much early strength gain is neural (motor-unit recruitment, firing rate). Drugs don't supply this; only training does.
- **The anabolic signal needs loading to be *directed*.** IGF-1/mTORC1 raises protein-synthesis capacity globally, but mechanical load determines *which* muscle converts it into functional contractile tissue. Unloaded → diffuse, less functional mass. (Same load-direction principle as [leucine](leucine-and-mtorc1.md); it is why "tesamorelin as an adjunct to exercise" trials exist.)

*Hypothesis, not established:* IGF-1 also stimulates fibroblasts, so in muscle already undergoing fibro-fatty conversion some anabolic drive could feed [fibrosis](antifibrotic-therapies.md) rather than muscle.

## The pincer — why this pairing is specifically fragile

Tesamorelin's anabolic signal **requires mechanical loading** to be directed into contractile protein. Dantrolene **reduces the mechanical loading** the muscle can generate. So dantrolene does not merely carry its own weakness side effect — it degrades the exact input tesamorelin depends on.

**Predicted failure mode if unmanaged:** CPK falls (dantrolene working), serum IGF-1 rises (tesamorelin working *on the pituitary*), lean mass rises or — given the receptor-trafficking defect — may not rise at all, and function does not move — because the training stimulus in the middle was too damped to convert either into strength. That is 2009 with extra steps. See the biomarker-trap principle in [pathway-map-and-agent-ranking](pathway-map-and-agent-ranking.md).

## Managing it — practical mitigations

- **Train in the drug trough.** With an ~8–9 h half-life, dosing ~10 pm leaves roughly 25–35% remaining by mid-afternoon. Training then gives maximal Ca²⁺ availability (best force *and* best adaptation signal) while overnight retains peak protection. Dose timing converts the conflict into a scheduling problem.
- **Start low (50 mg)** and titrate only if CPK demands it — most protection is already there.
- **Favour isometric holds and slow concentric work.** Isometrics generate high tension with minimal shortening and minimal damage → maximum mechanical signal per unit of membrane stress, useful when the calcium arm is pharmacologically damped.
- **Reinforce the nutrient arm.** Leucine-rich protein around training: if the mechanical input to mTORC1 is weaker, do not let the amino-acid input also be limiting.
- **Quantify the force cost.** Dynamometry on vs off dantrolene. Small penalty at low dose → plan is sound. Large penalty → consider the **vamorolone** swap, which has no force-damping mechanism at all.
- **Add a mitochondrial agent (SS-31)** so training capacity is not additionally ATP-limited — and note SS-31 is orthogonal, whereas MOTS-c's AMPK→mTORC1 inhibition would compete with tesamorelin ([comparison](ampk-and-mitochondrial-agents-compared.md)).

## Related

- [Dantrolene and vamorolone](dantrolene-and-vamorolone.md), [tesamorelin](tesamorelin.md), [leucine and mTORC1](leucine-and-mtorc1.md)
- [Exercise and training](exercise-and-training.md) — the safe-loading rules this operates inside
- [Pathway map and agent ranking](pathway-map-and-agent-ranking.md), [dysferlin and LGMD2B](dysferlin-and-lgmd2b.md)
