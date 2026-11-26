# L-Leucine and the mTORC1 Axis

Leucine is the most potent single amino acid for switching on **mTORC1**, the master anabolic switch driving muscle protein synthesis. Relevant to LGMD2B as the nutrient half of the anabolic strategy — but with a real safety tension (autophagy) that argues for pulsed rather than continuous use.

## Terminology: mTOR vs mTORC1 vs mTORC2

**mTOR** (mechanistic Target Of Rapamycin) is a single serine/threonine kinase. On its own it has no defined function — it must assemble with partner proteins, yielding **two distinct complexes**:

| | mTORC1 | mTORC2 |
|---|---|---|
| Defining partner | RAPTOR | RICTOR |
| Rapamycin sensitivity | sensitive (acutely) | largely insensitive acutely |
| Senses | amino acids (leucine), energy status (AMPK), growth factors (Akt→TSC→Rheb), oxygen | growth factors / PI3K |
| Key outputs | protein synthesis (S6K1, 4E-BP1), lipid synthesis, **suppresses autophagy** (ULK1, TFEB) | phosphorylates Akt (Ser473), SGK1, PKCα → cytoskeleton, survival, insulin signaling |
| Relevance here | the muscle-growth and autophagy switch | insulin sensitivity / glucose handling |

"mTOR" in muscle contexts is loose shorthand for **mTORC1**, and everything in this wiki runs through mTORC1 specifically: leucine's Sestrin2/GATOR2/Rag route, [tesamorelin](tesamorelin.md)'s IGF-1→Akt→TSC→Rheb route, the AMPK inhibitory input from [metformin and MOTS-c](ampk-and-mitochondrial-agents-compared.md), and the autophagy suppression behind the safety caution below.

Why the distinction matters clinically: the autophagy problem is **mTORC1-specific**, so the ideal is modulating mTORC1 without touching mTORC2. And chronic rapamycin's glucose intolerance arises because prolonged exposure eventually inhibits **mTORC2** as well — which supports Akt and insulin signaling. Relevant background given this patient's insulin resistance and fatty liver: "just inhibit mTOR for autophagy" is not a free lunch.

## Mechanism — "activates," not merely "amplifies"

mTORC1 requires **two separate inputs** before it switches on, and leucine supplies only one:

1. **Nutrient / amino-acid arm (leucine).** Leucine is directly *sensed*: it binds **Sestrin2**, releasing Sestrin2's inhibition of **GATOR2**, and acts via the **Rag GTPases** to recruit mTORC1 to the lysosomal surface. Signal = "building material is available." (Leucyl-tRNA synthetase is another leucine-sensing route.)
2. **Growth-factor arm (IGF-1 / insulin).** Via PI3K/Akt → TSC1/2 → **Rheb**, which actually flips mTORC1 on once it is at the lysosome.

So leucine is best described as **activating / permitting** mTORC1 (providing amino-acid sufficiency) rather than amplifying an existing signal.

**Synergy with tesamorelin:** leucine supplies the nutrient arm; [tesamorelin](tesamorelin.md) (→ IGF-1) supplies the growth-factor arm. They converge on mTORC1 from two different directions — genuine synergy, not redundancy, since neither input alone fully activates it.

## Evidence quality

- **Strong:** leucine potently triggers mTORC1 / muscle protein synthesis; leucine-enriched EAAs stimulate anabolism at lower doses than whole protein.
- **Mixed:** leucine *alone* often disappoints — e.g. it did **not** preserve muscle protein synthesis or muscle mass during leg immobilization (double-blind trial). Likely the "leucine paradox": leucine flips the *switch* but the other amino acids are the *building material*. **Leucine-rich complete protein or full EAAs > isolated leucine.**
- **Absent:** no leucine studies in dysferlinopathy. Everything below is extrapolation.

## Safety — the mTORC1/autophagy tension (important)

*Full treatment of the autophagy side — why it matters in LGMD2B, which agents promote it, and which collide — is in [autophagy](autophagy.md).*

Leucine itself is a safe, food-derived amino acid; the concern is not toxicity but **strategy**. The evidence leans *against* chronically elevated mTORC1 in muscular dystrophy:

- **Sustained mTORC1 activation in skeletal muscle causes a severe late-onset myopathy** — it blocks autophagy, so ubiquitinated protein aggregates and damaged mitochondria accumulate. Acute activation builds muscle; *chronic* activation causes atrophy.
- **In DMD, mTORC1 is already elevated**, and *inhibiting* it (rapamycin or a low-protein diet) restored autophagy, reduced myofiber damage, and **improved dystrophic muscle strength** — autophagy-dependently.
- A 2024 study found **leucyl-tRNA synthetase (part of the leucine-sensing machinery) contributes to muscle weakness in a DMD model via mTORC1 activation and autophagy suppression** — the leucine pathway itself implicated in weakness.
- **In dysferlinopathy:** autophagy appears *protective* — it clears mutant dysferlin aggregates, and blocking autophagy (Atg5 deficiency) worsens the phenotype. Separately, an **AMPK activator rescued membrane repair** in dysferlin-deficient human myotubes — AMPK being mTORC1's opposite number.

Two mitigating notes: the "clear misfolded dysferlin aggregates" rationale applies mainly to **missense** genotypes — with a null/frameshift genotype (e.g. 927delG, see [genotype-and-precision-therapy](genotype-and-precision-therapy.md)) little or no dysferlin protein is made, so that specific argument is weaker, though autophagy still matters for clearing damaged mitochondria. And the harm signal concerns *sustained* elevation, not intermittent stimulation.

## Dosing — how much, and in what form

**Per-bolus threshold.** Maximal MPS stimulation needs roughly **2–3 g leucine per bolus** in young adults, and **~3–4 g** with age or anabolic resistance. So ~2 g/dose sits at the bottom edge; **~3 g is the more reliable target** for an older or muscle-depleted patient.

**Form matters more than the number.** Two reasons isolated leucine underperforms:
- **The leucine paradox** — leucine flips the mTORC1 *switch*, but the other essential amino acids are the *building material*. Without them, synthesis stalls (the likely explanation for the negative immobilization trial above).
- **Transporter competition** — leucine shares the **LAT1** transporter with valine and isoleucine, so isolated leucine can *lower* their plasma levels, which is counterproductive.

**Priority order:**
1. **Total daily protein ~1.6 g/kg/day** — nothing else in the anabolic arm works without this.
2. **25–30 g complete protein per meal** (whey post-training is ideal) → naturally delivers ~2.5–3 g leucine *plus* the full EAA complement.
3. **Isolated leucine only as a top-up** — to push a protein-poor meal over threshold, or immediately post-training.

Leucine-enriched EAA blends are a reasonable middle option (full EAA profile with extra leucine).

**Highest-value timing:** post-training, alongside protein (and creatine if used). A second daily dose adds little unless that meal is protein-poor.

**Open trade-off — pre-sleep protein.** Pre-sleep casein is well established for overnight MPS, but it conflicts with preserving a low-mTORC1 overnight window for autophagy. Given autophagy appears protective in dysferlinopathy, the current lean is to keep the overnight fast clean — a judgment call, not settled science.

## Practical rules

- **Pulse, don't saturate.** Concentrate leucine around training/recovery windows and preserve genuine low-mTORC1 periods (overnight fast, gaps between doses) so autophagy/mitophagy can run. See [mitochondrial-proteostasis-adjuncts](mitochondrial-proteostasis-adjuncts.md).
- **Use leucine-rich complete protein / full EAAs**, not isolated leucine alone (substrate as well as signal).
- **Separate it in time from the AMPK/mitochondrial agents** ([metformin](metformin.md), [MOTS-c](mots-c.md)) — mTORC1 and AMPK are opposing signals, so continuous stacking is self-cancelling. Tesamorelin is dosed at night/fasted, so daytime training-adjacent leucine fits cleanly.
- It is an argument **against** maximizing the anabolic stack (relevant to adding ipamorelin — that is more mTORC1 drive, not less).
- Also supports post-exertion recovery feeding — see [post-ejaculation-weakness](post-ejaculation-weakness.md).

## Is the muscle-specific effect (calf) real?

Leucine is systemic — it reaches every muscle and cannot "target" the gastrocnemius. If a muscle-specific effect is real, the difference is in the **muscles**, not the supplement. Candidate explanations:

1. **Load-direction (leading):** an anabolic signal needs a mechanical stimulus to act on. The calf receives constant daily concentric loading (walking, standing, push-off); a quadriceps that is both more fat-replaced and relatively under-loaded (stairs/squatting avoided) has less to respond with. **Prediction: adding safe concentric, submaximal quadriceps loading should let leucine work there too** — see [exercise-and-training](exercise-and-training.md).
2. **Salvageable tissue:** anabolism requires viable fibers. Where muscle is already fibro-fatty replaced there is nothing to build. Per the [natural-history data](disease-progression-natural-history.md), after age 35 the thigh progresses fastest — so quadriceps may be past the responsive stage. **Fat-fraction MRI would show which muscles still have viable tissue.**
3. **Fiber type (weak):** type II fibers carry more downstream mTORC1 machinery (higher S6K1, eEF2) than type I, so they may respond more to an mTORC1-driven signal. But gastrocnemius and vastus lateralis have broadly similar type II content, so this does not cleanly predict calf-over-quad.

## Related

- [Tesamorelin](tesamorelin.md) — the growth-factor arm; synergistic with leucine's nutrient arm
- [Exercise and training](exercise-and-training.md) — loading directs the anabolic signal
- [AMPK and mitochondrial agents compared](ampk-and-mitochondrial-agents-compared.md) — the opposing AMPK axis
- [Mitochondrial/proteostasis adjuncts](mitochondrial-proteostasis-adjuncts.md) — the autophagy node leucine opposes
- [Myostatin inhibition](myostatin-inhibition-apitegromab.md) — the other "just grow the muscle" route, and why it backfires here

## Sources

- Sustained mTORC1 activation inhibits autophagy and causes late-onset myopathy (Cell Metab): https://www.sciencedirect.com/science/article/pii/S1550413113001198
- The mTORC1–autophagy axis in skeletal muscle diseases (review): https://www.mdpi.com/1422-0067/24/1/297
- Leucyl-tRNA synthetase contributes to muscle weakness via mTORC1 activation / autophagy suppression in DMD: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11393824/
- Autophagy in skeletal muscle diseases (incl. dysferlin aggregate clearance): https://pmc.ncbi.nlm.nih.gov/articles/PMC8027491/
- Leucine did not preserve muscle protein synthesis or mass during leg immobilization (RCT): https://pmc.ncbi.nlm.nih.gov/articles/PMC13084588/
- mTORC1 signaling in individual human muscle fibers (type II > type I capacity): https://pmc.ncbi.nlm.nih.gov/articles/PMC6603157/
- Translational research and therapeutic perspectives in dysferlinopathies (AMPK activator rescues membrane repair): https://link.springer.com/article/10.2119/molmed.2011.00084
