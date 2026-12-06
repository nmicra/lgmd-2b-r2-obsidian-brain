# Niacin (nicotinic acid, vitamin B3)

NAD+ precursor. **Never tested in dysferlinopathy** — nor has any other NAD+ booster. Everything here is inference from mitochondrial myopathy and mdx (Duchenne) data. Researched 2026-12-01.

**Estimate:** plausible but modest energy benefit, a real benefit for fatty liver, and one disease-specific risk (CD38 → RyR sensitisation) that keeps it below what the patient already takes. Mid-table in the [ranking](pathway-map-and-agent-ranking.md).

## Mechanism in skeletal muscle

Niacin raises NAD+, which mitochondria need to turn fuel into ATP. NAD+ also feeds three enzyme families relevant here:

- **Sirtuins** — switch on mitochondrial biogenesis and antioxidant defences.
- **PARPs** — consume NAD+ during DNA-damage repair. In mdx mice PARP activity is high, NAMPT is reduced, and muscle NAD+ is depleted.
- **CD38** — breaks NAD+ into **cADPR and NAADP**, two Ca²⁺-releasing messengers. **cADPR sensitises ryanodine receptors**; CD38 products also positively modulate TRPM2.

## Human evidence — Pirinen et al., *Cell Metabolism* 2020

Adult-onset **mitochondrial myopathy** (a different disease). Open-label pilot.

- Niacin titrated up to **750–1000 mg/day**; 10 months in patients, 4 months in matched controls. Slow-release product.
- Blood NAD+ rose in all subjects, up to **8-fold**; patients' muscle NAD+ reached control levels.
- **Muscle strength and mitochondrial biogenesis increased in all subjects.**
- **Liver fat fell by up to 50%** in patients.
- Some patients showed an **anaemia tendency**.

Caveats: small, unblinded, and the patients were **NAD+-deficient at baseline**. The authors state high-dose niacin is medical therapy, to be used only where deficiency is shown, physician-initiated, with follow-up; rapid dose increases and sudden stops are both discouraged. The title's "cures" overstates the design.

## Dystrophy evidence — mixed

- **For:** nicotinamide riboside (NR) raised NAD+ and improved muscle function and heart pathology in mdx and mdx/Utr⁻/⁻ mice, with lower PARylation and better mitochondrial function (Ryu 2016).
- **Against:** a later mdx study using eccentric injury found NR did **not** significantly change the muscle's molecular phenotype — **inhibiting CD38 worked better than adding precursor.**
- **CD38 in mdx** (de Zélicourt 2022): deleting CD38 restored NAD+, normalised pathological spontaneous Ca²⁺ activity, reduced fibrosis/inflammation, and improved limb and diaphragm function; an anti-CD38 antibody prevented the abnormal Ca²⁺ activity in human DMD cultured muscle.
- In humans, NR alters the muscle NAD+ metabolome but has not increased mitochondrial biogenesis.

## Expected effect in LGMD2B

**For**

- **Energy axis.** The patient has responded to three energy-raising agents ([MOTS-c](mots-c.md), [SS-31](ss-31.md), [shilajit](shilajit.md)), so this lever moves for him. Niacin is an accessible agent on it.
- **Fatty liver.** The liver-fat result is directly relevant to him.
- **Anti-leak (speculative).** Better mitochondrial function → less ROS → less RyR1 S-nitrosylation → possibly less leak. Same untested chain as for SS-31. See [ryr1-leak-and-selective-suppression](ryr1-leak-and-selective-suppression.md).

**Against**

- ⚠️ **CD38 concern — my inference, not shown in dysferlin-deficient muscle.** If CD38 is active in his muscle, more NAD+ means more substrate for cADPR, which sensitises the channel that already leaks. Niacin could push the [primary defect](dysferlin-and-lgmd2b.md) the wrong way. Whether CD38 is upregulated in dysferlinopathy is unknown.
- **Unknown deficiency.** Benefit in Pirinen tracked correction of a deficit. Whether dysferlin-deficient muscle is NAD+-depleted is unknown.

Realistic gain: some endurance/energy and less liver fat. Not strength, not slower progression.

## Risks specific to this patient

- **Flushing/vasodilation → falls** — see below.
- **Blood glucose** — niacin raises it; fatty liver and body composition suggest existing insulin resistance.
- **Liver monitoring is confounded** — niacin liver injury occurs mainly with sustained-release forms around 3 g/day. His ALT/AST are probably already raised from muscle, so use **GGT and bilirubin** instead. (Compare the creatine→creatinine artifact in [creatine](creatine.md).)
- **Anaemia tendency** (Pirinen).
- **Muscle** — rare myopathy reports, mostly alongside statins.
- **Cardiovascular** — Ferrell 2024 (*Nat Med*): niacin terminal metabolites 2PY/4PY associated with ~1.6–2× 3-year major cardiac event risk (top vs bottom quartile); 4PY raised VCAM-1 in mice. Association, not proof of harm.

## Flushing, vasodilation and fall risk

*Not searched — standard pharmacology plus reasoning about his case.*

**The flush.** Niacin activates GPR109A on skin cells → prostaglandin release → skin vessels widen. Immediate-release: starts 15–30 min after a dose, lasts about an hour. Tolerance builds over days to weeks. Widened skin vessels lower vascular resistance; some people get a brief blood-pressure dip on standing. Dizziness and (rarely) fainting are listed side effects.

**Why the same dip matters more for him**

- **Weak calf pump (inference).** Calf contractions return blood to the heart on standing; his calves are his most affected muscles.
- **No recovery reflex.** He cannot take a fast corrective step or stiffen the ankles, so a two-second wobble becomes a fall.
- **Slow, effortful rising** — longest exposure exactly when pressure is lowest.
- **Stacking factors** — loose stools from magnesium (volume loss), possibly nattokinase (mild BP lowering), alcohol, hot showers, hot drinks.
- **Cost per fall** — may not get up alone; an immobilising injury costs muscle he won't regain.

**Magnitude.** Fainting from niacin is uncommon. Risk is concentrated in the first weeks and after each dose increase: low-probability, high-cost.

**Mitigation**

- Start low, raise slowly (as in Pirinen).
- Take with food, seated; stay seated 1–2 hours.
- No alcohol, hot showers or hot drinks around the dose.
- **Timing trade-off:** bedtime dosing is conventional, but night bathroom trips are already his highest-risk moment — a daytime dose while seated is safer for him.
- Pre-dose aspirin is the standard flush blunter, but adds bleeding risk on top of nattokinase + omega-3 → specialist question.
- "No-flush" niacin (inositol hexanicotinate) releases little free niacin, so probably doesn't raise NAD+ either. Nicotinamide doesn't flush but is a different compound with weaker muscle evidence (and inhibits sirtuins at high dose).
- **Pre-check:** blood pressure lying, then at 1 and 3 minutes standing. A notable drop at baseline makes niacin a bigger concern.

## If it is ever trialled

Specialist decision. Test it the way dantrolene should have been tested: **alone**, with CK and a timed functional test before and after, and stop if CK rises or he feels weaker — **a CK rise would be the sign that the CD38 concern is real.** Beware the [biomarker trap](pathway-map-and-agent-ranking.md): a higher blood NAD+ number is not the endpoint.

## Open questions

- Is muscle or blood NAD+ low in dysferlinopathy?
- Is CD38 upregulated in dysferlin-deficient muscle?
- Would a CD38 inhibitor be the better tool than a precursor, as in mdx?

## Related

- [Mitochondrial + proteostasis adjuncts](mitochondrial-proteostasis-adjuncts.md) — NR/NMN
- [LGMD2B mitochondrial dysfunction](lgmd2b-mitochondrial-dysfunction.md)
- [RyR1 leak and selective suppression](ryr1-leak-and-selective-suppression.md)
- [AMPK and mitochondrial agents compared](ampk-and-mitochondrial-agents-compared.md)
- [Treatment cautions](treatment-cautions.md)

## Sources

- Pirinen et al. 2020, *Cell Metab* 31(6):1078–1090: https://pubmed.ncbi.nlm.nih.gov/32386566/
- University of Helsinki niacin FAQ (Suomalainen-Wartiovaara): https://www.helsinki.fi/en/researchgroups/mitochondrial-medicine/faq-niacin
- de Zélicourt et al. 2022, CD38-NADase in DMD, *EMBO Mol Med*: https://pmc.ncbi.nlm.nih.gov/articles/PMC9081905
- Ryu et al. 2016, NAD+ repletion in mdx, *Sci Transl Med*: https://pmc.ncbi.nlm.nih.gov/articles/PMC5535761
- Later mdx study, NR vs CD38 inhibition: https://pmc.ncbi.nlm.nih.gov/articles/PMC7579925
- NAD+ therapeutics and exercise adaptation in humans: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9734213/
- Safety considerations with niacin therapy: https://pubmed.ncbi.nlm.nih.gov/17368274/
- Merck Manual, niacin toxicity: https://www.merckmanuals.com/professional/nutritional-disorders/vitamin-deficiency%2C-dependency%2C-and-toxicity/niacin-toxicity
- Ferrell et al. 2024, *Nat Med* 30(2):424–434: https://pubmed.ncbi.nlm.nih.gov/38374343/
