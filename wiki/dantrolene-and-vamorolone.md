# Dantrolene and Vamorolone (and the Duke lab-muscle study)

> ## Dantrolene status: STOPPED (2026-11)
>
> **Retried in his current advanced condition** (walks only indoors; two sticks outdoors):
> - **50 mg** → **extremely weak.** Effect strong for ~12 h, gone by ~16 h.
> - **Reduced to 25 mg** → still too weak to work.
> - **Stopped.**
>
> **This is not a dosing problem.** The force tax of non-selective RyR1 inhibition is fixed; what changed is his **remaining force reserve**, which is now too small to pay it. Lowering the dose lowers the tax but also the benefit, and there is no longer a window between them. Threading the dose was the whole game (see below) and the game is over.
>
> **The target was right; the tool was blunt.** The [leak-first model](dysferlin-and-lgmd2b.md) states dantrolene's rationale precisely — it inhibits RyR1 and blocks **CICR**, interrupting a self-perpetuating loop, which is a clean explanation for the historical **65% CPK drop**. But it is **non-selective**: it suppresses the pathological leak *and* voltage-induced release, and his transients are **already reduced** by SR store depletion from that leak. Blocking more release in an already-depleted system is exactly the wrong subtraction.
>
> **Strategic consequence: stop suppressing RyR1 globally, suppress the leak selectively.** See [RyR1 leak and selective suppression](ryr1-leak-and-selective-suppression.md).

Based on Khodabukus et al., "Bioengineered Model of Human LGMD2B Skeletal Muscle Reveals Roles of Intracellular Calcium Overload in Contractile and Metabolic Dysfunction in Dysferlinopathy," *Advanced Science* 2024 (Duke, funded partly by the Jain Foundation).

## The study, in plain terms

The team grew **living human LGMD2B muscle in a dish** ("myobundles") from patients' own stem cells — the first working 3D human model of the disease. It let them study *just the muscle*, without the confusing whole-body effects seen in mice or patients. What they found:

- **The weakness is not from malformed muscle.** The diseased fibers looked structurally normal. The problem is how the muscle *handles calcium*.
- **The calcium store springs a leak.** Muscle contracts by releasing calcium from an internal reservoir (the sarcoplasmic reticulum, SR). In LGMD2B muscle this reservoir leaks, so there's less calcium to release on demand → weaker contractions, and too much loose calcium sitting inside the cell (**intracellular calcium overload**).
- **Damage goes unrepaired** (the expected dysferlin membrane-repair failure).
- **The muscle can't burn fat for fuel** (impaired fatty-acid oxidation / mitochondrial dysfunction), which helps explain the disease's odd hallmark: **fat building up *inside* the muscle fibers** before they degenerate.

This is strong outside validation of the [calcium-overload hub](dysferlin-and-lgmd2b.md) and the [mitochondrial/energy dysfunction](lgmd2b-mitochondrial-dysfunction.md) already in this wiki.

## What the two drugs did

Testing two existing drugs (found in mouse studies, **not yet tested in dysferlinopathy patients**): together, **dantrolene and vamorolone stopped the calcium leak, helped the membrane repair itself, and restored much of the lost strength.** They partly reduced the fat build-up but did *not* fully fix it, and did *not* restore efficient fat-burning.

## ✅ Confirmed by Bloch directly (Dec 2026) — why it made him weaker

The explanation this wiki reconstructed from mechanism has now been stated by the author of the primary work, and the supporting data are in his 2017 paper (*J Physiol* 595(15):5191–5207, Fig. 2 and Fig. 4B).

> *"Dantrolene has a similar activity to S107, but it also suppresses normal Ca release (the data are also in the attached paper), which probably accounts for your feeling weaker when you were taking it."* — R.J. Bloch, correspondence

**The controlled comparison exists, in one figure.** In dysferlin-null mouse fibres subjected to osmotic shock injury:

| Drug (10 µM) | Protects against injury? | Cost to normal voltage-induced transient? |
|---|---|---|
| **Dantrolene** | Yes | **Yes** — concentration-dependent inhibition (Fig. 2) |
| **S107** (Rycal) | Yes | **None detectable** (n=12, uninjured A/J and A/W) |

So the "right target, blunt tool" reading is no longer inference. Dantrolene's protective action and its force cost are **separable properties**, and a compound exists that has the first without the second. See [RyR1 leak and selective suppression](ryr1-leak-and-selective-suppression.md).

This also closes the question of whether a lower dose would have worked. The inhibition is intrinsic to dantrolene's mechanism, not a dosing artefact — consistent with what happened at 50 mg and again at 25 mg.

## How dantrolene works (the mechanics)

Dantrolene calms an **overactive calcium-release channel called the ryanodine receptor (RyR1)** — the gate on the SR calcium reservoir. By dialing that channel down, it **plugs the calcium leak** and lowers the intracellular calcium overload.

Why that helps LGMD2B muscle: calcium overload is toxic. Too much loose calcium (a) switches on calcium-dependent enzymes (calpains) that chew up muscle proteins, (b) poisons mitochondria (worsening energy production and fat-burning), and (c) jams both contraction and the membrane-repair machinery. By bringing calcium back toward a normal range, dantrolene reduces ongoing self-damage, lets the mitochondria and repair machinery work better, and restores contraction strength. It's skeletal-muscle selective (barely touches the heart's RyR2) and is already an approved drug (for malignant hyperthermia and muscle spasticity).

## How vamorolone works (the mechanics) — with an important nuance

Vamorolone (VBP15, brand Agamree) is a **"dissociative steroid,"** FDA-approved for Duchenne muscular dystrophy. It's chemically close to classic steroids and binds the same glucocorticoid receptor, but it's modified (it lacks the 11-oxygen group), which lets it **keep the useful anti-inflammatory action (NF-κB inhibition) while dropping much of the harmful side-effect machinery** (the gene-activation that causes bone loss and growth stunting). Two extra properties make it relevant here:

- **It stabilizes the muscle membrane** — it inserts into the membrane's lipid layer and physically holds it together. (Notably, ordinary prednisolone does the *opposite* — it destabilizes membranes.) For a disease of failed membrane repair, a membrane-stabilizing drug is mechanistically attractive.
- It also blocks the mineralocorticoid receptor.

### What "glucocorticoid receptor agonist" actually means

The **glucocorticoid receptor (GR)** is not a cell-surface receptor — it sits inside the cell, held by chaperone proteins (HSP90 and others), and is a **ligand-activated transcription factor**. Lipophilic steroids drift through the membrane, bind GR, release the chaperones, and the complex enters the nucleus to change gene expression. "Agonist" = binds and *activates* the receptor (vs an antagonist, which blocks it).

**GR then does two mechanistically opposite jobs — this split is the whole story:**

| | Transactivation | Transrepression |
|---|---|---|
| Mechanism | two GR molecules dimerize, bind **GREs** (glucocorticoid response elements) in DNA, switch genes **on** | a single GR **tethers to NF-κB / AP-1** and shuts them down, without binding DNA itself |
| Consequence | most of the **harm**: gluconeogenesis (hyperglycemia), bone loss, skin thinning, growth suppression, and the **muscle-atrophy program (FOXO1, MuRF1, atrogin-1)** | the **benefit**: anti-inflammatory activity |

Conventional steroids do both. The "dissociative steroid" strategy is to keep transrepression and lose transactivation — i.e. a **biased agonist** that activates GR into a conformation favouring the useful output.

**How vamorolone achieves it (structural).** Every other corticosteroid carries an oxygen at carbon 11 (11β-hydroxyl or carbonyl). Vamorolone instead has a **double bond between C9 and C11** — no oxygen there. That removes a hydrogen bond between the ligand and **Asn564** of the receptor, which allosterically alters conformational dynamics at the **AF-2** surface, changing co-regulator recruitment and therefore the gene-expression profile. Measured result: prednisolone shows dose-dependent GRE-mediated transactivation; **vamorolone does not**, while retaining NF-κB transrepression.

**Two further properties:**
- **MR flipped from agonist to antagonist.** Prednisolone is a strong agonist at both GR and the mineralocorticoid receptor; MR agonism drives sodium/water retention, blood-pressure rise, potassium loss. Vamorolone binds MR but **blocks** it.
- **Membrane stabilization (non-genomic).** Independent of receptor signaling, it inserts into the lipid bilayer and stabilizes it — while prednisolone *destabilizes* membranes.

### Why this specifically matters in dysferlinopathy

The two properties of conventional steroids most likely to harm a dysferlinopathy patient are exactly the two vamorolone was engineered against:

1. **Transactivation-driven muscle atrophy** (FOXO1/MuRF1/atrogin-1) — switching on a wasting program in a disease already losing muscle.
2. **Membrane destabilization** — in a disease whose entire pathology is a membrane that cannot hold together.

Vamorolone removes the first and **reverses** the second. Those are plausibly the mechanisms behind the deflazacort harm signal — which is why "vamorolone is a steroid, so it must harm here" is too blunt an inference.

**Honest caveats:** dissociation is **relative, not absolute** — a reduced side-effect profile, not a clean one. HPA-axis suppression still occurs (less than prednisone), so it must be **tapered, not stopped abruptly**. And none of this has been tested in a dysferlinopathy patient; the case rests on mechanism + the LGMD2B lab model + human DMD data.

**Critical caution — do not confuse this with "steroids are okay now."** Classic corticosteroids (prednisone, deflazacort) are [contraindicated in dysferlinopathy](treatment-cautions.md) — they cause harm. Vamorolone is mechanistically *different* (dissociative + membrane-stabilizing rather than membrane-destabilizing), and it helped in this dish — but this was a **lab model, not a patient**, and vamorolone has **not been tested in dysferlinopathy patients.** It's a promising, distinct candidate that would need dysferlinopathy-specific testing; it is not a green light for steroids.

## Which one for strength and mobility? And can they combine?

**The central irony: dantrolene is the more on-target fix but is also a muscle *relaxant*.** It attacks the most upstream druggable node (the calcium leak), so on paper it is the more disease-modifying action. But its 50-year day job is as a muscle relaxant (spasticity, malignant hyperthermia) — it works by reducing calcium release, which is also what makes a muscle contract hard. So there is a dose-dependent tension: too little doesn't fix the leak; too much blunts normal contraction and causes weakness, drowsiness, and fatigue (its most common side effects). For a strength/mobility goal, the beneficial window (stop the *pathological* leak without over-damping *physiological* contraction) is the whole game — and the Duke result was an optimized lab dose, not a proven patient dose. Also needs liver monitoring (hepatotoxicity).

**Vamorolone is less upstream but better aligned with the strength/mobility goal** — and is the only one of the two with *human* muscular-dystrophy function data: in Duchenne trials it improved motor function (stand/walk/climb times), the exact mobility endpoint that matters. It stabilizes the membrane (fits the core defect), calms inflammation (secondary damage), has no inherent "relaxant" action working against contraction, and is FDA-approved (for DMD), so access is easier. Its catch is the unresolved steroid question (see [treatment-cautions](treatment-cautions.md)): it is a dissociative, membrane-*stabilizing* steroid — mechanistically unlike the harmful classic steroids — but untested in dysferlinopathy patients.

*The dose-window argument above is now settled empirically: there was no window at 50 mg or 25 mg. See the status block at the top.*

**Lean for this patient (strength + mobility):** **vamorolone** as the more promising single agent — it has actual human motor-function improvement (DMD), no built-in muscle-weakening action, and is accessible. Dantrolene is the more mechanistically elegant root-cause fix but its relaxant nature makes it the riskier bet against a strength goal unless a specialist threads the dose.

**Can they be used together? Yes — and it's the rational, complementary pair the Duke study actually tested together (best result).** They hit different nodes: dantrolene fixes the calcium leak (upstream cause); vamorolone stabilizes the membrane + calms inflammation and improves function (parallel arms). Theoretical synergy for the strength concern: vamorolone's pro-function effect could partly offset dantrolene's relaxant dampening, letting dantrolene do its calcium job while contraction/mobility hold up. Cautions: the combination stacks both drugs' monitoring burdens (dantrolene liver + sedation; vamorolone steroid-class effects and the unresolved dysferlinopathy-safety question), and it has only been shown **in a dish, never in a dysferlinopathy patient.** Specialist-designed dosing and monitoring only.

## How vamorolone compares to the wiki's other agents (what it's most similar to)

Vamorolone targets **two pathways at once**, which is why no single other agent fully matches it:

1. **Anti-inflammatory via NF-κB inhibition** (it keeps the "transrepression" half of steroid action).
2. **Membrane stabilization** (inserts into the lipid bilayer and holds the sarcolemma together).

Mapped against the wiki, it straddles two families:

- **NF-κB / anti-inflammatory axis:** closest relatives are [KPV](kpv.md) and [GHK-Cu](ghk-cu.md) (the dedicated NF-κB inhibitors). [Metformin](metformin.md), [MOTS-c](mots-c.md), and [shilajit](shilajit.md) also suppress NF-κB, but as a secondary effect.
- **Membrane-stabilization axis:** closest relatives are the [membrane sealants](membrane-sealants.md) (P188, MG53) and, loosely, [plasmalogens](plasmalogens-membrane-support.md).

**Most similar single compound = [KPV](kpv.md).** Both occupy the same strategic niche: *steroid-like anti-inflammation without the steroid harm* — KPV by not being a steroid at all (α-MSH fragment that matched prednisolone in models), vamorolone by being a modified steroid that keeps anti-inflammatory action while shedding side effects. Different chemistry, same purpose — valuable because classic steroids are [contraindicated here](treatment-cautions.md).

**Closest "multi-pathway-in-one-molecule" analog = [GHK-Cu](ghk-cu.md)** — also a genuine multi-node agent, though its breadth runs through antioxidant/anti-fibrosis rather than membrane stabilization, so it matches vamorolone in *style* (one molecule, several nodes) more than in the *specific* pathways.

**What has no wiki equivalent:** vamorolone's particular *pairing* of NF-κB inhibition + membrane stabilization in one molecule — which is exactly why it worked in the LGMD2B model (hitting inflammation and membrane fragility simultaneously). KPV does the inflammation arm but not the membrane; P188/MG53 do the membrane arm but not inflammation.

## Dantrolene does not suppress mTORC1 (unlike metformin)

Measured: dantrolene left **mTOR and AMPK activity unaltered** while raising autophagic flux at the lysosomal level. So unlike [metformin](metformin.md) (AMPK → direct mTORC1 inhibition), dantrolene leaves the anabolic signalling node intact — **[leucine](leucine-and-mtorc1.md)'s nutrient arm and [tesamorelin](tesamorelin.md)'s growth-factor arm both still work at full strength on dantrolene.** Its blunting of training is via reduced force (mechanical input) and the parallel calcineurin/CaMKII pathways, not via mTORC1. It is also anti-catabolic (less calpain proteolysis) without suppressing synthesis. Full analysis: [training-signal-and-drug-interference](training-signal-and-drug-interference.md).

Practical counterweight: [creatine](creatine.md) raises force capacity via the phosphocreatine/ATP system — neither calcium- nor mTORC1-dependent — making it the natural offset to dantrolene's relaxant effect.

## Interaction alert — dantrolene vs urolithin A (now moot)

**Resolved by circumstance: dantrolene is stopped, so this interaction no longer constrains anything. [Urolithin A](urolithin-a.md) is now testable alone, with CK as the readout.** The analysis is kept because it would apply again to any future RyR1-directed agent.

[Urolithin A](urolithin-a.md) induces mitophagy **by raising intracellular calcium** (ER release → DRP1 fission → mitophagy; plus CaMKII-δ/Nrf2-driven biogenesis), and calcium chelation abolishes its benefit entirely. Dantrolene exists to *reduce* calcium release. The two therefore push the same variable in opposite directions — **never introduce both in the same experimental phase.**

Unresolved and decisive: dantrolene is selective for **RyR1**, while UA's effect implicates **IP3R (ITPR)** — a different ER channel. If UA acts via IP3R, dantrolene may not block it and the two could coexist. There is even a speculative upside: UA's calcium activates CaMKII-δ, precisely the adaptation signal dantrolene blunts (see [training-signal-and-drug-interference](training-signal-and-drug-interference.md)), so UA might partially restore what dantrolene suppresses. Untested.

## Dantrolene timing (for a strength/mobility goal) — historical

*Superseded: dantrolene was retried and stopped (top of page). Evening dosing was the best available mitigation and it was not enough — at 50 mg the weakness was severe for ~12 h, which no timing strategy accommodates. Retained for the mechanism.*

For the full mechanism of how dantrolene's calcium damping blunts *both* the force generated and the Ca²⁺-driven adaptation signal (calcineurin/NFAT, CaMKII/PGC-1α), and how to manage it, see [training-signal-and-drug-interference](training-signal-and-drug-interference.md).

**Dose in the evening / a few hours before sleep.** Two reasons: (1) dantrolene is sedating, so the drowsiness lands during sleep instead of the day; (2) it parks the peak *relaxant / force-damping* effect overnight, so daytime — when strength and walking matter — falls on the dose's downslope. Its ~8–9 h half-life still leaves meaningful membrane protection through the next day after the acute weakness has faded. This directly targets the problem that sank the original trial (feeling weaker on it). Pairs cleanly with evening [tesamorelin](tesamorelin.md), which is also dosed at night (empty stomach) to ride the natural sleep GH pulse.

## Caveats

- Preclinical proof-of-concept in a **muscle-only lab model** (no immune or fat cells) — not a clinical trial. The next step is adding those cell types.
- The drugs restored strength and repair but **did not fully fix** fat accumulation or restore fat-burning.
- Dantrolene has its own long-term considerations (e.g. liver monitoring) and neither drug is proven in dysferlinopathy patients — specialist-only territory.

## Why it matters

It pinpoints **calcium overload as a central, druggable node** downstream of the membrane defect, and identifies two *already-existing* drugs that hit it — a faster route to the clinic than building a therapy from scratch. Dantrolene is the cleanest new candidate aimed at the calcium node; vamorolone is an intriguing membrane-stabilizing steroid that may sidestep the usual steroid harm (unproven in this disease).

## Related

- [Dysferlin and LGMD2B](dysferlin-and-lgmd2b.md) — calcium overload as the hub after membrane failure
- [Mitochondrial dysfunction](lgmd2b-mitochondrial-dysfunction.md) — the impaired fat-burning / lipid build-up
- [Treatment cautions](treatment-cautions.md) — why classic steroids are out (and how vamorolone differs)
- [RyR1 leak and selective suppression](ryr1-leak-and-selective-suppression.md) — where the calcium strategy goes now that dantrolene is out
- [Experimental strategy](experimental-strategy.md), [membrane sealants](membrane-sealants.md)

## Sources

- Khodabukus et al., Adv Sci 2024, DOI 10.1002/advs.202400188: https://onlinelibrary.wiley.com/doi/10.1002/advs.202400188
- Duke Pratt news summary: https://pratt.duke.edu/news/lab-muscle-lgmd2b/
- Dantrolene inhibits SR Ca²⁺ release via RyR (J Biol Chem): https://www.jbc.org/article/S0021-9258(18)68000-7/fulltext
- Vamorolone (VBP15): anti-inflammatory + membrane-stabilizer without side effects: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3799580/
- Disruption of a key ligand–H-bond network drives dissociative properties in vamorolone (Asn564 / AF-2 mechanism), PNAS: https://www.pnas.org/doi/10.1073/pnas.2006890117
- Structural mechanism of a partial GR agonist functioning as an MR antagonist: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12585777/
- Vamorolone trial in DMD — dose-related improvement of muscle function (Neurology): https://www.neurology.org/doi/10.1212/WNL.0000000000008168
- ReveraGen — vamorolone mechanism of action: https://reveragen.com/vamorolone/mechanism-of-action/
