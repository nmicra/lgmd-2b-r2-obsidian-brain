# Mechanism-of-Action Schematics

Step-by-step pathway diagrams for the two compounds covered by the source schematics: [MOTS-c](mots-c.md) and [SS-31](ss-31.md). These are not alternative diagrams of the same mechanism — they are separate, non-overlapping schematics for two different peptides.

_Note on the bracketed numbers below: they are the original source guide's own citation numbers, carried over from the raw capture. That guide's bibliography was not included in the capture, so the numbers are **unresolved** — treat them as provenance markers, not references. Verified primary sources for the key claims are listed at the end. (They were previously written as `[[2]]`-style double brackets, which Obsidian read as links to non-existent notes; now plain text.)_

## MOTS-c: folate-AMPK axis

1. **Mitochondrial stress signal.** Exercise, metabolic stress, or membrane damage raises MOTS-c expression/release from mitochondria; MOTS-c translocates to cytoplasm and nucleus (requires a metabolic stress signal). [src 7]

2. **Primary mechanism — folate-AMPK axis activation.** MOTS-c inhibits DHFR (dihydrofolate reductase) in the folate/one-carbon metabolism pathway [src 2]. Inhibiting the folate cycle blocks de novo purine synthesis, causing **AICAR** to accumulate — AICAR is a direct AMPK activator. This reflects true energy status rather than artificial agonism [src 2]. AMPK phosphorylation at Thr172 marks activation.

3. **Downstream AMPK effects in skeletal muscle.**
   - GLUT4 translocation → increased glucose uptake (1.6-fold in myotubes) [src 2]
   - ACC phosphorylation → reduced lipogenesis
   - CPT1 activation → increased fatty acid oxidation
   - PGC-1α activation → increased mitochondrial biogenesis and oxidative capacity [src 3]
   - mTORC1 inhibition → increased autophagy/mitophagy (note the opposing axis in [leucine and mTORC1](leucine-and-mtorc1.md))

4. **Secondary pathways — antioxidant and anti-inflammatory.**
   - Nrf2-ARE activation: MOTS-c promotes Nrf2 nuclear translocation, raising HO-1, NQO1, SOD, catalase; enhanced antioxidant defense [src 48]
   - NF-κB suppression: lower ROS → less IKK activation → less IκB degradation → reduced NF-κB nuclear translocation [src 48]; reduced TNF-α, IL-6, IL-1β, COX-2 [src 10] and the broader inflammatory cytokine cascade

5. **Nuclear translocation and gene regulation.** Under metabolic stress MOTS-c enters the nucleus, binds DNA response elements, and modulates transcription of metabolic genes (glycolysis, OXPHOS), stress-response genes (HSPs via HSF1) [src 7], and antioxidant genes (via Nrf2 cooperation).

6. **Functional outcomes in muscle.** Increased exercise capacity and endurance [src 27]; increased metabolic flexibility; reduced oxidative damage and inflammation; improved mitochondrial quality control (mitophagy); reduced muscle atrophy signaling (myostatin down) [src 70]. *Caution: "myostatin down" is a favourable-sounding endpoint, but deliberate myostatin inhibition is [contraindicated in dysferlinopathy](myostatin-inhibition-apitegromab.md).*

## SS-31 (elamipretide): cardiolipin stabilization

1. **Mitochondrial targeting.** The alternating aromatic-cationic structure exploits the inner-membrane potential ΔΨₘ (150–180 mV), concentrating the peptide >1,000-fold (reported 1,000–5,000×) in mitochondria versus cytoplasm [src 5]. Preferentially active in damaged mitochondria.

2. **Cardiolipin stabilization (core mechanism).** Cardiolipin (CL) is a phospholipid unique to the inner mitochondrial membrane (~20% of its lipids). CL anchors cytochrome c to enable electron transfer from Complex III to Complex IV. Oxidative stress peroxidizes CL → cytochrome c detaches → electron leakage. SS-31 binds CL through **hydrophobic insertion** of its aromatic residues (dimethyl-Tyr, Phe) into the acyl-chain core plus **electrostatic attraction** of its D-Arg/Lys residues to CL's anionic phosphates, stabilizing CL–protein interactions and restoring cytochrome c positioning [src 5]. It also reduces cytochrome c's peroxidase activity, breaking the feedback loop that further oxidizes CL, and helps maintain ETC supercomplex organization.

   *Clarification: the raw note stated SS-31 "binds oxidized cardiolipin, not healthy cardiolipin." The published mechanism describes binding cardiolipin via the electrostatic/hydrophobic interaction above, with functional selectivity for damaged/dysfunctional mitochondria — a softer claim than strict oxidized-CL-only binding.*

3. **Prevention of pathological ROS generation.** Stabilized cytochrome c restores normal electron flow, reducing electron backup at Complexes I and III; superoxide (O₂⁻) production drops 68–74% [src 5], with downstream reductions in H₂O₂, •OH, and peroxynitrite. This works **upstream** (prevents ROS) rather than by downstream scavenging (vitamin E, NAC, CoQ10).

4. **Bioenergetic restoration.** Improved electron transport chain efficiency; increased ATP (19% in heart-failure trials) [src 5]; reduced mitochondrial permeability transition pore opening → reduced apoptosis; preserved mitochondrial morphology and cristae.

5. **Secondary anti-inflammatory effects.** Reduced mitochondrial ROS → less NF-κB activation and less NLRP3 inflammasome priming; reduced release of mitochondrial DAMPs (mtDNA, formyl peptides, ATP) that activate TLRs. Elamipretide alone reduced inflammation markers by ~34% in mdx mice [src: MDA poster].

## Note

The source files provide schematics only for MOTS-c and SS-31. [KPV](kpv.md)'s mechanism (direct NF-κB inhibition via IκB-α stabilization) is described elsewhere in the guides but not rendered as a step schematic here.

## Verified primary sources

- **MOTS-c / folate–AMPK mechanism** — Lee C et al., "The mitochondrial-derived peptide MOTS-c promotes metabolic homeostasis and reduces obesity and insulin resistance," *Cell Metabolism* 2015: https://www.cell.com/cell-metabolism/fulltext/S1550-4131(15)00061-3
- **SS-31 membrane interaction / cardiolipin mechanism** — "The mitochondria-targeted peptide SS-31 binds lipid bilayers and modulates surface electrostatics as a key component of its mechanism of action" (PMC7247319): https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7247319/
- **SS-31 mitochondrial protein interaction landscape** — PNAS 2020: https://www.pnas.org/doi/10.1073/pnas.2002250117

## Related

- [MOTS-c](mots-c.md), [SS-31](ss-31.md)
- [LGMD2B mitochondrial dysfunction](lgmd2b-mitochondrial-dysfunction.md)
- [AMPK and mitochondrial agents compared](ampk-and-mitochondrial-agents-compared.md)
- [Pathway map and agent ranking](pathway-map-and-agent-ranking.md)
