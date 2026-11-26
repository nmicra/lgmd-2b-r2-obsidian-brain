# Dysferlin and LGMD2B

Dysferlin is the protein lost or deficient in LGMD2B (LGMD R2 / dysferlinopathy).

> **Model revised (2026-11) after Lukyanenko, Muriel & Bloch, *Cells* 2025 and *JGP* 2026.** The older "failed membrane repair → Ca²⁺ influx" cascade is probably **the wrong ordering**. Dysferlin is primarily a **transverse-tubule protein concentrated at triad junctions**, and membrane repair in dysferlin-null muscle is **largely intact after physiological injury**. The primary defect appears to be **Ca²⁺ leak at the triad junction**. The old model is retained below for comparison.

## Where dysferlin actually is

Using pH-sensitive GFP (pHluorin) tagging, Bloch's lab showed dysferlin's **C-terminus faces the transverse-tubule lumen** — identifying it as a **T-tubule protein**, not a sarcolemmal one. With antigen unmasking it localizes to double rows of puncta flanking each Z-line, and **colocalizes almost perfectly with RyR1** — i.e. at **triad junctions**, where T-tubule and SR terminal cisternae meet. Earlier reports of sarcolemmal localization appear to be an artifact of unfixed, snap-frozen preparation.

Dysferlin can extend ≥25 nm from the T-tubule surface, and the triad cleft is only 20–25 nm wide — so it can reach both T-tubule proteins (LTCC/DHPR, junctophilin) and SR-side proteins (RyR1, calmodulin, FKBP12). Co-immunoprecipitation identifies **both LTCC and RyR1 as potential ligands**.

## Structure

- 7 C2 domains (C2A–C2G), calcium-binding; plus a later-identified C2-FerA domain
- Transmembrane domain (22 aa, <15 residues extracellular), FerA/FerB, DysFI/DysFC
- ~230 kDa, 2080-aa form predominant in skeletal muscle; mRNA ~6.9 kb
- Cryo-EM resolves all domains **except C2A**, which is highly mobile — tethered to the core by a ~100-residue linker

## Membrane repair is real but NOT the core defect

Evidence that repair is largely intact and insufficient to explain disease:

- Dysferlin-null A/J mice given repeated **high-strain eccentric contractions in vivo resealed the sarcolemma immediately** — the same number of fibers took up injected dye and retained it equally well for three days as controls. Fiber death came **days later**, from massive delayed inflammation, not failed sealing.
- **Myoferlin** overexpression restored laser-wounding repair → mice still showed histopathology.
- Patient-derived **minidysferlin** supported repair → no histological improvement and **no protection from eccentric injury**.
- **"Nanodysferlin"** supported substantial repair → only partially suppressed pathology.
- The laser-wounding assay that built the repair model likely damages **T-tubules** as well, and dysferlin-null T-tubules are more fragile — which would produce apparent "repair failure" that is really T-tubule damage.

Their conclusion: dysferlin's role as a repair protein **"is not sufficient for muscle health."**

Note also: protection against eccentric injury in vivo is afforded by **diltiazem**, an L-type Ca²⁺ channel blocker — implying Ca²⁺ entry, not unsealed membrane, drives the damage.

## The leak-first model (current best account)

1. **Small but significant Ca²⁺ leak** from SR through **RyR1** into the triad junctional cleft.
2. → **depletes terminal cisternae stores** → smaller Ca²⁺ transients.
3. → raised junctional [Ca²⁺] **lowers the driving force** for Ca²⁺ exit from the SR → transient falls further.
4. → elevated junctional [Ca²⁺] triggers **CICR (Ca²⁺-induced Ca²⁺ release)** → **Ca²⁺ waves**.
5. CICR is **self-perpetuating "unless interrupted by biochemical or pharmacological means."**

**C2A's job:** per Bloch, *"largely to grab onto excessive Ca²⁺ and keep its levels low in the triad junctions."* It is a **fast local calcium buffer** — and specifically fast: dysferlin's C2A binds Ca²⁺ **more rapidly than other C2 domains**, which is why substituting PKCα's C2 domain fails to rescue signaling.

### Why a nanodomain buffer matters so much

The triad junction volume is ~7 × 10⁻²⁴ L. **At rest it contains less than one free Ca²⁺ ion.** Introducing a *single* ion raises local [Ca²⁺] above **1 µM** — versus 50–100 nM in resting myoplasm. There are ~40 RyR1 subunits in that space, and low-micromolar Ca²⁺ is enough to trigger CICR. So losing a fast local buffer has effects out of all proportion to the quantity of calcium involved.

This is why framing the disease as bulk "calcium overload" understates it: the problem is **local, amplifying, and self-sustaining**.

Dysferlinopathy and malignant hyperthermia are both described as **"couplonopathies"** — diseases of the LTCC–RyR1 couplon with excessive junctional Ca²⁺.

## What regulates the leak (the therapeutic handles)

See [RyR1 leak and selective suppression](ryr1-leak-and-selective-suppression.md) for the full treatment.

**Promotes leak:** RyR1 **S-nitrosylation** (NO from NOX2/NOX4), **PKA phosphorylation at S2843** (linked to weakness across many myopathies), ROS. **All three are activated by exercise.**

**Suppresses leak:** dantrolene/ryanodine/ruthenium red (non-selective RyR1 inhibition), **glutathione** (reverses nitrosylation), **Mg²⁺ ≥50 µM**, small exercise-associated pH drops, and **calstabin/FKBP12** (holds RyR1 closed; dissociates when the channel is hypernitrosylated or hyperphosphorylated).

## Downstream consequences (unchanged)

| Consequence | Mechanism | Downstream effect |
|---|---|---|
| Ca²⁺ dysregulation at the triad | Loss of C2A fast buffering → leak → CICR | Weak transients, waves, calpain activation |
| Mitochondrial Ca²⁺ overload | Excess cytosolic/junctional Ca²⁺ | [Mitochondrial dysfunction](lgmd2b-mitochondrial-dysfunction.md), ROS, impaired fat oxidation |
| DAMP release | Necrotic fiber contents leak | ATP, HMGB1, HSPs → immune activation, complement |
| Fibro-fatty replacement | Repeated damage, satellite-cell exhaustion, TGF-β1/FAPs | Loss of ambulation |

ROS feeds back onto RyR1 nitrosylation — making oxidative stress both a *consequence* and a *driver* of the leak. That loop is the most important new therapeutic implication.

## Previous model (superseded, kept for comparison)

Dysferlin loss → failed membrane repair → persistent Ca²⁺ influx → mitochondrial Ca²⁺ overload → mitochondrial dysfunction → damage + inflammation.

Not wholly wrong — Ca²⁺ entry through a damaged membrane still occurs and still matters — but it mislocates the primary lesion and over-weights membrane repair as a therapeutic target.

## Sources

- Lukyanenko V, Muriel J, Bloch RJ. "Dysferlin and the Regulation of Ca²⁺ Release in Skeletal Muscle," *Cells* 2025;14(21):1724: https://www.mdpi.com/2073-4409/14/21/1724
- Short B. "Unfurling the role of dysferlin's C2A domain," *J Gen Physiol* 2026;158(4):e202614054: https://rupress.org/jgp/article/158/4/e202614054/282736/Unfurling-the-role-of-dysferlin-s-C2A
- Lukyanenko et al., "Dysferlin's C2A domain supports normal Ca²⁺ signaling and membrane repair in dysferlin-null myofibers," *J Gen Physiol* 2026: https://doi.org/10.1085/jgp.202513844

## Related

- [RyR1 leak and selective suppression](ryr1-leak-and-selective-suppression.md) — the therapeutic handles
- [C2A gene therapy](c2a-gene-therapy.md) — Bloch's replacement strategy
- [Pathway map and agent ranking](pathway-map-and-agent-ranking.md), [mitochondrial dysfunction](lgmd2b-mitochondrial-dysfunction.md), [lgmd2b-inflammation](lgmd2b-inflammation.md)
- [Membrane sealants](membrane-sealants.md) — rationale weakened by this model
