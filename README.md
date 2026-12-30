# Pulse-Width-Addressed Nerve Control Test for Telling Paralysed Fish from Unconscious Fish

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Computer Vision](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=computer-vision)

---

### Why We Invented This Technology
Farmed fish such as salmon, trout, sea bass and carp suffer here: published estimates (recalled, not re-checked in this run) put farmed finfish killed each year at very roughly 80-170 billion. Many are never stunned; this problem covers the smaller but growing share, likely billions, that go through electrical or percussive stunners, where a failed stun can leave a fish aware while it is bled, gutted or chilled, for seconds to many minutes. The best check used today is a worker glancing at gill movement and eye reflexes. That is slow, covers only a sample, and can mislead because a fish that has been immobilised or exhausted may look unconscious; a recent review rates disagreement between behaviour and brain recordings as a high-likelihood, high-impact hazard for in-air electrical stunning. EEG brain recording is the stronger test, but it is essentially a laboratory method needing electrodes and trained staff, one fish at a time. The failure rate across commercial plants is not well known, which is part of the problem. The fish are the main ones helped; plant workers who handle struggling fish and farmers trying to meet welfare standards would also gain. If nothing changes, failed stuns will keep going unseen and uncorrected as fish farming grows. Sources: [PeerJ review of aquaculture stunning](https://peerj.com/articles/21258/); [Review of slaughter welfare protocols](https://pmc.ncbi.nlm.nih.gov/articles/PMC11428536/); [Animal Welfare review of wild-caught finfish stunning](https://www.cambridge.org/core/journals/animal-welfare/article/humane-stunning-or-stunkilling-in-the-slaughter-of-wildcaught-finfish-the-scientific-evidence-base/4CFE90827091C0C54F7CB5A6C04EF6B2).

### The Innovation
## Abstract
A motionless fish may be unconscious or merely paralysed, and every visual check today treats the two alike. This station treats stillness as unproven until the fish's ability to answer has been authenticated. Cameras look for a compensatory eye roll while a cradle tilts the fish in a random, pulse-width-coded sequence. If the eyes stay silent, narrow electrical pulses, too short to excite muscle directly, test whether nerve, neuromuscular junction and muscle still work. A fish goes to the knife only when the reflex is absent and this positive control succeeds. Paralysed, damaged or untestable fish are re-stunned. The method uses existing components, targets 20 fish per minute per lane, and is published openly for unrestricted use.

## Background & Prior Work
Workers look for breathing and eye roll, indicators formalised by [Kestin et al. (2002)](https://www.researchgate.net/publication/11448505_Protocol_for_assessing_brain_function_in_fish_and_the_effectiveness_of_methods_used_to_stun_and_kill_them). [One farm procedure](https://consultation.sepa.org.uk/permits/app2026-00001781-kames-fish-farming-limited-loc/user_uploads/9-kames-loch-tay--opr---harvesting-v1.pdf) assigns a worker to check every fish. A [2023 abstract](https://aquaeas.org/Program/PaperDetail/40483) warns that immobile fish may still be aware. EEG is [impractical in slaughterhouses](https://www.agrociwf.fr/media/7440109/improving-welfare-of-pangasius-at-slaughter.pdf). Unlike these checks, this design tests the output pathway before trusting silence.

**Incumbent and margin:** against hands-on eye-roll checking by workers, expect about 3.3× the throughput at 4.4× lower annual cost, plus paralysis detection that observation cannot provide.

**Basis (all estimates):** manual test 10 s/fish = 6/min; station 20/min; 20/6 = 3.3 workers × $40,000 = $133,000/year. Station $90,000/5 years + $12,000 upkeep = $30,000/year; 133/30 = 4.4.

## Competitive Landscape & Strategic Edge
Stunner manufacturers such as Baader, Optimar and Ace Aquatec (recalled) compete on delivering the stun, not on proving its effect in each animal. Patented [stunning apparatus](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7575507) acknowledges that unstunned fish can slip past. The obvious next product is a camera that classifies movement, but it would inherit the central error: a paralysed fish looks like a perfect stun, and training labels based on behaviour would teach the classifier that mistake. The blind spot is the missing positive control. Anaesthetists routinely test neuromuscular transmission; the fish-welfare sources found here do not describe doing so. The edge is therefore an interpretable physiological test, not a larger dataset, and it reports "untested" when it cannot decide.

## Core Concept
**Principle.** In authentication, no reply to a challenge proves nothing if the reply channel may be broken. The station therefore asks two questions. Does the brainstem answer a sensory challenge? If not, could the body have answered? Pulse width acts as the address selecting which biological link is tested. By Lapicque's relation, threshold current is I = Iᵣ(1 + c/W), where Iᵣ is rheobase, c chronaxie and W pulse width. Assume c ≈ 0.2 ms for motor nerve and 5 ms for directly stimulated muscle (mammalian-type values needing fish calibration). At W = 0.1 ms, nerve needs 3Iᵣ and muscle 51Iᵣ. At 10 ms, they need 1.02Iᵣ and 1.5Iᵣ. Narrow pulses thus travel through the nerve and junction, while wide pulses can bypass a blocked junction and falsely suggest a healthy pathway.

**Apparatus.** Fish ride belly-down in V-cradles, long axis across the conveyor, at 0.30 m pitch and 0.10 m/s. Each cradle tilts ±15° about the fish's long axis using a washdown-rated geared servo (about 7 N·m for a 5 kg fish, estimated). Two global-shutter cameras per side run at 100 frames/s and 0.2 mm/pixel, with cross-polarised 850 nm LEDs. Spring-loaded carbon-silicone pads (10 × 20 mm) contact freshwater-rinsed skin behind the orbit and below the gill cover, near the ocular and facial motor nerves. An isolated stimulator supplies charge-balanced biphasic pulses of 5–40 mA with 100 V compliance. A diverter leads to a percussive re-stunner.

**Challenge 1: coded tilt.** After 0.4 s of eye location, the cradle alternates sides through six dwells, three of 0.3 s and three of 0.7 s, in one of 20 random orders. With 0.15 s transitions, this takes 4.05 s. An intact vestibulo-ocular reflex rotates the two eyes in opposite dorsoventral directions relative to the head. Software tracks pupil centre against orbital rim, takes the left-minus-right difference D(t), and fits D(t) = g·θ(t−τ) + k·dθ/dt + b, where θ is head tilt measured from the image, normalised eye rotation is in degrees and τ is 0–0.2 s. Sustained gain g indicates reflex; k absorbs passive lag, and common motion cancels. Provisional rule: g > 0.05 with z > 4 means "answered". The same video measures gill-cover movement at 0.5–2 Hz; rhythmic excursion above 0.5 mm also means "answered". This second factor matters because a blow could disable the inner ear without abolishing awareness. Any answer sends the fish directly to re-stunning, without electrical testing.

**Challenge 2: nerve control.** Only silent fish receive this test. At one fixed current, four 0.35 s slots contain 200 ms bursts at 50 Hz with pulse widths of 0.05, 0.10 and 0.20 ms plus a zero-width sham, in random order. Each slot includes 150 ms of rest. The control passes if both an eye and a gill cover move in time with at least one real burst, wider pulses never respond less than narrower ones beyond noise, and the sham produces nothing. Voltage is recorded on every pulse; impedance outside 0.1–3 kΩ voids the test. Current is fixed per species and size class during calibration on terminally anaesthetised fish given a neuromuscular blocker: 0.20 ms pulses must produce no movement, and direct-muscle threshold width must be at least 1 ms, giving a fivefold guard band.

**Decision logic.**

| Eye roll or breathing | Narrow-pulse control | Verdict | Action |
|---|---|---|---|
| Present | Not run | Possibly aware | Re-stun |
| Absent | Pass | Silence is central | Release to knife |
| Absent | Fail | Paralysed or damaged | Re-stun |
| Absent | Void | Untested | Re-stun |

After re-stunning, an optional 5 ms burst separates junction block (movement returns) from muscle failure or lost contact (no movement), helping staff correct stunner settings. Re-stunned fish are retested; two failures trigger manual killing by a trained worker. A release is an expiring credential tied to cradle position: if cutting does not occur within a validated limit, initially 10 s, the fish must be retested. This covers line stoppages and recovery from reversible stuns.

**Evidence binding.** LED exposures alternate between 150 and 250 µs in a per-fish random code, visible as brightness steps on a reference patch. Video, tilt code, burst order, voltage and verdict are signed together, so old footage cannot pass for a current fish. Total station time is 0.4 + 4.05 + 1.4 + 0.2 = 6.05 s, or 0.61 m of travel with about two fish under test. An optional embodiment replaces mechanical tilt with wide-pulse galvanic vestibular stimulation. It is more compact, but could distress aware fish and is not recommended without separate welfare validation.

## Physics & Logical Feasibility
At 15° tilt, a gain of 0.05 rotates the eye 0.75°. For a 12 mm eye radius this moves the pupil 0.16 mm, or 0.8 pixels. With 1-pixel independent noise over about 150 sustained frames, standard error is roughly 0.16 pixels, giving z ≈ 5 per eye; correlated noise will reduce this. At 0.1 m/s, a 250 µs exposure blurs by only 0.025 mm.

At 40 mA, 1 kΩ and 0.2 ms per phase, each biphasic pulse delivers 0.64 mJ, so heating is negligible. If muscle and nerve rheobases are equal, a current reaching nerve threshold at 0.1 ms reaches muscle only at 2.5 ms.

Critical assumptions are that fish chronaxies remain well separated in the cold, that surface pads reach the target nerves, and that reflex loss is a conservative indicator of insensibility. Each needs species-specific proof; the last requires EEG.

## Implementation Readiness & Key Constraints
A people-run programme of about 24–30 months is estimated at $3.4 million:

- **Months 0–9 ($1.1M):** nerve and muscle calibration, with simultaneous EEG, under ethical approval.
- **Months 6–16 ($1.0M):** washdown station, tracking software and safety interlocks.
- **Months 14–27 ($0.8M):** shadow-mode trials on salmon, trout and one warm-water species.
- **Certification ($0.3M) and contingency ($0.2M).**

Stop criteria come first: abandon a species if narrow pulses cannot pass the blocker test, or if EEG shows awareness in any released fish without a correctable cause. The operating target is under 10% unnecessary re-stuns. Main challenges are seawater shunting current around the nerve, eye damage from percussive blows, seizure movement masking the control, and fish slipping in cradles. Existing servos, cameras, stimulators and industrial computers suffice.

## Utility & Purpose
The invention addresses fish being cut or iced while aware but unable to show it. Its first beneficiaries are the fish, whose silence would no longer be accepted as proof. Processing workers gain relief from rapid, stressful judgements, and welfare officers gain a reason code for every animal. Stunner operators learn whether failures reflect missed blows, paralysing electrical settings or poor contact. Immediate uses are commissioning new stunners, auditing electrical stunning recipes and gating every fish on salmon and trout lines. Smaller plants could use a single-cradle version for sampling before buying a full lane. No worker needs to interpret waveforms; the station outputs release, re-stun or manual attention.

## Potential Applications & Impact
In research, the station could replace an ambiguous "no response" score with "no response, pathway verified", improving comparisons between stunning methods. In industry, it could gate gutting, gill cutting or chilling. With different reflexes and electrode geometry, the same logic might be studied in poultry, or in veterinary anaesthesia where paralysis hides awareness.

The wider contribution to computer vision is a positive-control layer for negative detections. Many systems interpret absence of movement as a state, although occlusion, damage or paralysis can produce the same image. Actively proving that the subject could have responded makes absence informative. Over time, regulators could specify verified-negative testing instead of relying on observation alone. Open per-fish records could also expose stunner settings that make fish still without making them insensible, pushing equipment design toward genuine loss of consciousness.

## Market/Adoption Feasibility (If Applicable)
Estimated station cost is $90,000: cameras and lights $8,000, twelve servo cradles $18,000, stimulators $6,000, computing $4,000, frame and controls $24,000, re-stunner $10,000, and assembly $20,000. One lane at 20 fish per minute handles 9,600 fish per eight-hour shift. At $30,000 per year and 250 single-shift days, that is about 1.3 cents per fish. A plant processing 100 fish per minute would need five lanes, making floor space a significant barrier. Adoption could begin with stunner validation, then retailer welfare schemes, then full gating. Open publication permits local manufacture and competing suppliers, while standard components simplify repair.

## Risk & Counterarguments
The gravest error is releasing an aware fish. That could occur if both sensory input and breathing rhythm fail while awareness persists; the motor control cannot exclude this, so EEG validation is essential. Damage to central eye-movement circuits poses a similar gap. [Norway's 2025 assessment](https://vkm.no/download/18.403921ea19776a4cf8e9cc2d/1750254888134/Publikasjon_Assessment%20of%20welfare%20aspects%20in%20stunning%20and%20killing%20of%20farmed%20fish.pdf) likewise wants EEG validation behind on-site indicators. Nerve pulses might be unpleasant to an aware, paralysed fish; they are brief, follow the tilt test, and lead to re-stunning on failure. The six-second test also delays cutting, so stun duration must cover it. High re-stun rates could damage product. Electrical isolation, guarding, hygiene approval and animal-research authorisation are mandatory.

## Open Questions & Future Research Directions
Key measurements include nerve and muscle chronaxies at 2–15 °C, reflex gain across species, and the order in which eye roll, breathing and brain responses disappear and return. Researchers should determine whether oxygen depletion or muscle exhaustion changes the pulse-width guard band. Flatfish need different cradles and eye geometry; catfish may need different reflexes altogether. Shorter tilt codes could raise throughput if gains prove large. Non-contact magnetic nerve stimulation deserves investigation, although its cost and focality are uncertain. Shared, anonymised recordings with simultaneous EEG would allow independent groups to set thresholds and challenge the method's assumptions.

## Novelty Threshold Justification
**Medium Novelty:** a cross-domain synthesis with a new central decision mechanism. The closest slaughter practice is manual eye-roll assessment under [Kestin et al.](https://www.researchgate.net/publication/11448505_Protocol_for_assessing_brain_function_in_fish_and_the_effectiveness_of_methods_used_to_stun_and_kill_them). The closest machine-vision patent found is [US 8,886,578](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8886578), covering automatic vestibulo-ocular classification. Recalled anaesthesia analogues are train-of-four monitoring and the isolated forearm technique. New relative to these is accepting a camera-observed absent reflex only after nerve-selective narrow pulses prove the same animal's response pathway works, then gating slaughter on that conjunction. Coded tilt, sham bursts and expiring release strengthen it. The three searches found no such combination, but they reviewed excerpts only and do not establish freedom from prior art.

## References & Prior Art Checks
- [Kestin et al., 2002](https://www.researchgate.net/publication/11448505_Protocol_for_assessing_brain_function_in_fish_and_the_effectiveness_of_methods_used_to_stun_and_kill_them), fish brain-function protocol.
- [VKM Report 2025:05](https://vkm.no/download/18.403921ea19776a4cf8e9cc2d/1750254888134/Publikasjon_Assessment%20of%20welfare%20aspects%20in%20stunning%20and%20killing%20of%20farmed%20fish.pdf).
- [US 8,886,578](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8886578); [US 7,575,507](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7575507).
- Recalled: Lapicque's strength–duration relation; Ali, Utting and Gray (1970), train-of-four; Tunstall (1977), isolated forearm technique.

**Prior art searched:**
1. "automated camera detection of consciousness in stunned fish slaughter line vestibulo-ocular reflex eye roll machine vision patent": used Kestin, VKM, CIWF pangasius guidance, US 8,886,578.
2. "stunned animal slaughter verify unconsciousness versus paralysis neuromuscular block nerve stimulation positive control pulse width evoked eye movement apparatus fish" (the tool reported running a shortened version): used Aquaculture Europe 2023, VKM.
3. "patent fish stunning verification sensor camera opercular movement detect insufficiently stunned salmon re-stun before bleeding automatic each fish electrical stimulus response": used US 7,575,507, Kames procedure.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/pulse-width-addressed-nerve-control-test-for-telling-paralysed-fish-from-unconscious-fish)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-pulse-width-addressed-nerve-control-test-for-telling-paralysed-fish-from-unconscious-fish)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-pulse-width-addressed-nerve-control-test-for-telling-paralysed-fish-from-unconscious-fish)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Pulse-Width-Addressed-Nerve-Control-Test-for-Telling-Paralysed-Fish-from-Unconscious-Fish.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Pulse-Width-Addressed-Nerve-Control-Test-for-Telling-Paralysed-Fish-fr.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Pulse-Width-Addressed-Nerve-Control-Test-for-Telling-Paralysed-Fish-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/WNCohbZzuQYpszV1DFPpwex6G0p7JXkqRTpTBHcdDOQ)
- [View Implementation Guide on Arweave](https://arweave.net/9FaQDB5AJ78jnjusaOHBy3W6D5jy1PH_x30C5YjBRcc)

**Suggested Citation:**
> Unpatentable.org (2026). *Pulse-Width-Addressed Nerve Control Test for Telling Paralysed Fish from Unconscious Fish.* Defensive Publication Series.
> https://unpatentable.org/innovation/pulse-width-addressed-nerve-control-test-for-telling-paralysed-fish-from-unconscious-fish

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Computer Vision",
  "published": "2026-12-30",
  "arweave_main_tx": "WNCohbZzuQYpszV1DFPpwex6G0p7JXkqRTpTBHcdDOQ",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "9FaQDB5AJ78jnjusaOHBy3W6D5jy1PH_x30C5YjBRcc",
  "value_unlocked": "$0.345B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
