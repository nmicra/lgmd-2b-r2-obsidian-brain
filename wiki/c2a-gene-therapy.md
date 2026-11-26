# C2A Gene Therapy (Bloch Lab)

Single-AAV gene therapy delivering an engineered mini-protein that reproduces dysferlin's essential function. **Mouse-stage.** The most promising dysferlinopathy-specific program reviewed here — and conceptually the cleanest, because it targets the [primary defect](dysferlin-and-lgmd2b.md) rather than a downstream branch.

## The problem it solves

Full-length dysferlin's coding sequence (~6.9 kb mRNA) is **too large for a single AAV**. Most programs split it across two viruses (dual-AAV) or use truncated "mini/nano-dysferlin" forms. Bloch's lab took a different route: dissect the protein and ask which single piece carries the essential job, using their Ca²⁺-signaling assay as the readout.

The answer was **C2A**, the N-terminal domain — which acts as a **fast local Ca²⁺ buffer** at the triad junction.

## C2A is specific, not generic

The specificity evidence is unusually clean:

- Full-length wild-type dysferlin transfected into dysferlin-null fibers **restores normal Ca²⁺ signaling**.
- Dysferlin carrying **pathogenic point mutations in C2A**, or **lacking C2A entirely** → **fails to rescue**.
- Dysferlin with C2A **replaced by homologous C2 domains from other proteins** (e.g. PKCα) → **also fails**.

Likely explanation: dysferlin's C2A **binds Ca²⁺ more rapidly** than other C2 domains. Speed, not just affinity, is the functional property.

## The targeting problem, and the construct

A working replacement must do three things: hold Ca²⁺ signaling near healthy levels (especially post-injury), suppress post-injury Ca²⁺ waves, and **arrive at the triad junction** rather than diffusing through the cell.

The three-construct experiment:

| Construct | Ca²⁺ waves | Localization | Active? |
|---|---|---|---|
| `DysfC2A` alone | 13% | **not** at triad junctions | yes — "almost as active as dysferlin" |
| `2xPKCαC2` alone | 57% | **at** triad junctions | **no** |
| `2xPKCαC2-DysfC2A` | 15% | at triad junctions | **yes** |

The working part goes to the wrong address; the targeting part does nothing alone; fused, you get both. On recovery-after-injury the fusion reached ~0.75 versus full-length dysferlin's ~0.66 — **slightly exceeding native dysferlin** on that measure. Bloch: the fusion "gets to triad junctions better than the C2A domain alone and is more efficient at restoring the Ca²⁺ transient and suppressing Ca²⁺ waves after osmotic shock injury."

In collaboration with Noah Weisleder's group, C2A and PKCα C2 domains — alone or combined — were **also sufficient to support membrane repair** after laser wounding. So the construct covers both of dysferlin's known functions.

## Mouse results (AAV-delivered)

Packaged into a **single AAV** and given to LGMD R2 mice:
- Ca²⁺ release **recovered**
- Muscle **inflammation markers dropped significantly**
- Treated muscles generated **more contractile force** and were **less susceptible to injury**
- Worked at a **low viral dose**

Both practical advantages matter: one AAV rather than two, and low dose — because **high-dose AAV carries real toxicity risk in humans**.

## Status and honest limits

**Everything is in mice.** Nothing has been tested in people, and improvements in mouse muscle do not guarantee improvements a person would feel.

**Next steps per the lab:** refining the virus for efficiency and durability, testing the improved version in LGMD R2 mice over ~a year, then "several years after that to initiate clinical trials (if everything works as we hope)." The **seven-year figure** mentioned in the webinar Q&A was explicitly described as **hypothetical, not a schedule**. Between animal work and a treated patient sits a full drug-development process and regulatory review; many programs do not get there.

## Biomarker work (parallel)

The lab is developing a **blood/urine biomarker of muscle damage** so future trials can measure success: a small fragment from the end of **titin**, which appears in serum and urine in some muscular dystrophies. They will test human and mouse samples to see whether it tracks LGMD R2. If the gene therapy works as expected, treated mice should show far less of the fragment.

Compare with [fat-fraction MRI](disease-progression-natural-history.md), currently the better-validated progression measure, and the [annexin signature](annexins.md) as an alternative biopsy-based marker.

## Relevance to this patient

**Mutation-agnostic** — it replaces a function, not a gene sequence, so a 927delG null genotype is no obstacle (see [genotype-and-precision-therapy](genotype-and-precision-therapy.md)). Single AAV at low dose is a genuine safety advantage over dual-AAV approaches.

**But:** years away, nothing available now, and an **open question** of whether restoring calcium handling helps muscle already substantially replaced by fat and fibrosis — most gene-therapy mouse work treats young animals, while trial candidates are adults decades into disease. That question has been put to the lab.

## Sources

- Short B, "Unfurling the role of dysferlin's C2A domain," *J Gen Physiol* 2026;158(4):e202614054: https://rupress.org/jgp/article/158/4/e202614054/282736/Unfurling-the-role-of-dysferlin-s-C2A
- Lukyanenko et al., "Dysferlin's C2A domain supports normal Ca²⁺ signaling and membrane repair in dysferlin-null myofibers," *J Gen Physiol* 2026: https://doi.org/10.1085/jgp.202513844
- Lukyanenko V, Muriel J, Bloch RJ, *Cells* 2025;14(21):1724: https://www.mdpi.com/2073-4409/14/21/1724
- Jain Foundation webinar, Dr. Robert Bloch (Nov 2026) — slides archived in `dr-bloch slides/`

## Related

- [Dysferlin and LGMD2B](dysferlin-and-lgmd2b.md) — why C2A matters
- [RyR1 leak and selective suppression](ryr1-leak-and-selective-suppression.md) — the pharmacological alternatives
- [Clinical trials landscape](clinical-trials-landscape.md) — other gene-therapy programs and the Jain registry
