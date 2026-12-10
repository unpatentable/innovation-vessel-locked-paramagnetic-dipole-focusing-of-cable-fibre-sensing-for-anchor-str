# Vessel-Locked Paramagnetic Dipole Focusing of Cable Fibre Sensing for Anchor Strike Warning

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Critical Infrastructure Protection](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=critical-infrastructure-protection)

---

### Why We Invented This Technology
Subsea cables carry nearly all intercontinental internet, payment and telephone traffic. By industry estimates (recalled, not checked in this run) they suffer roughly 150-200 faults a year, most from ship anchors and fishing gear. Each break can take days to weeks and a multi-million-dollar repair ship to fix, and island and coastal nations served by only one or two cables can lose banking, telemedicine and emergency communications for millions of people. Recent work shows the cable's own fibre can sense the threat: Ramirez-Torres et al. (IEEE JSTARS, July 2026) detected vessels from a submarine fibre with F1 above 90% and about 141 m mean distance error, and Vuong et al. (J. Phys.: Conf. Ser. 3299, April 2026) recorded anchor-drop impacts as distinct 25-35 Hz signatures in controlled nearshore tests. A Springer paper (October 2026) fused ship-tracking data with acoustic data for threat warning. What is still missing is detection of a dragging anchor (shown so far only in a 2025 vendor trial), reach beyond the near-shore stretch, and a way to turn a detection into a warning the ship receives before the cable is cut.

### The Innovation
## Abstract
Current cable-protection systems detect seabed disturbances with distributed acoustic sensing (DAS) and only afterwards correlate them with AIS tracks. This concept inverts that order. Every vessel near the cable is modelled as a planar "paramagnetic" moment: a hull-to-seabed-contact dipole that aligns with wind, current or towing direction under Langevin (von Mises) statistics. The fibre array is continuously focused on each dipole's predicted tip, moving with the hull. A two-speed near-field lens tests whether that specific vessel has gear on the bottom, separates swinging from dragging, computes time-to-cable and triggers addressed AIS/VHF alerts. A low-cost first-span interrogator keeps it affordable for single-cable island links.

## Background & Prior Work
Seabed DAS already senses waves, microseisms and ships (Lindsey et al. 2019; Williams et al. 2019; Rivet et al. 2021). Vendors report trawl tracking via seabed-propagating waves ([ASN](https://www.asn.com/fiber-sensing/)) and separate vessel and dragged-anchor signatures ([AP Sensing](https://www.apsensing.com/media/1813/download/2025-03%20Enhancing%20Coastal%20Critical%20Infrastructure%20Protection%20with%20Distributed%20Acoustic%20Sensing%20-%20Drapp%20B._DAS_Critical_Infrastructure_Subsea_Cables.pdf?v=1)). DAS–AIS fusion is established: the [CableGuard](https://github.com/hedesiustefan/CableGuard) simulator, [Sea-Scan](https://arxiv.org/pdf/2606.21326), [DAS-AIS association patterns](https://arxiv.org/pdf/2607.02536), and a hydrophone–AIS [evidence-fusion model](https://link.springer.com/article/10.1007/s44163-026-02461-z). An [NTNU thesis](https://ntnuopen.ntnu.no/ntnu-xmlui/handle/11250/3150824?locale-attribute=en) beamforms ships with AIS as ground truth.

In the material retrieved, AIS is a label or post-detection correlate. Detection is a blind corridor search, and the hull is treated as the source although the anchor or trawl doors lie tens to hundreds of metres away. A straight cable also cannot tell left from right, and fixed windows smear moving sources. This concept makes the AIS track the steering prior and the hull–gear offset the identity key.

## Competitive Landscape & Strategic Edge
ASN, AP Sensing, Marlinks, Hengtong and similar suppliers sell high-performance interrogators with machine-learning classifiers, priced for wind-farm and trunk-cable owners. Open projects add AI agents on top of generic detections. All compete on sensor range and classifier accuracy.

The blind spot is that association is treated as a bookkeeping step after detection. Conditioning the focus on each vessel cuts the hypothesis space by orders of magnitude and permits long co-moving integration. It also resolves side ambiguity and yields identity for free. A modest interrogator built from telecom parts can therefore do the job. The second blind spot is weather: dragging is forced by wind and current, yet no retrieved system uses forcing to steer sensing.

## Core Concept
**Principle and inversion.** The vessel is the hypothesis and the fibre is focused to test it. Paramagnetic focusing is applied as a statistical-mechanical isomorphism, not as magnetic hardware, because direct magneto-optic anchor sensing is infeasible (see Feasibility). A paramagnet is an ensemble of independent moments that align with an applied field in proportion to field over agitation, with no memory. A hexapole lens focuses only the species with the right moment. Here each vessel k carries a moment **d** = X·û(θ), the horizontal vector from its hull reference point to its seabed-contact point. The reference point is the bow for anchors and the stern for towed gear. The "field" is the net environmental force (anchored) or the reversed velocity (towing or underway).

**Sensing layer.** One φ-OTDR interrogator sits at each landing, on a spare fibre or an out-of-band wavelength where the supplier permits.
- **Optics:** laser linewidth ≤2 kHz, 100 ns pulses from an acousto-optic modulator, coherent polarisation-diverse receiver.
- **Acquisition:** 10 m gauge, 250 MS/s digitiser, GPS-disciplined clock.
- **Coverage:** to the first repeater or about 60 km (estimate).
- **Pulse rate:** bounded by round-trip time. For 80 km, 2nL/c = 0.78 ms, so ≤1.27 kHz; use 1 kHz.
- **Output:** roughly 6,000–8,000 channels at 1–200 Hz.
- **AIS receiver:** supplies position, course and speed, heading and dimension fields.

**Moment model.** For an anchored vessel the yaw potential is U(θ) = −F·X·cos(θ−θ_F). The force is F = ½ρ_aC_aA_wU² + ½ρ_wC_wA_uV² (vector sum), with areas from AIS dimensions and ship-type tables. Under stochastic gust and wave torque the stationary bearing density is

p(θ) = exp[κ·cos(θ−θ_F)] / (2π·I₀(κ)), κ = F·X/Θ.

Its mean alignment is the planar Langevin function I₁(κ)/I₀(κ). The agitation Θ is not assumed. κ is fitted from each vessel's AIS heading scatter R̄ by κ ≈ R̄(2−R̄²)/(1−R̄²), then scaled as κ ∝ U² for nowcasts. Offset ranges, with water depth D:
- **Anchors:** X ∈ [1.5D, 8D], covering scope 3–8.
- **Trawls:** X ∈ [2D, 5D] plus sweep length.
- **Underway vessels:** θ_F = course + 180°, κ ≥ 30.

The prior support (bearing half-width 2/√κ) defines the focal spot. This is typically tens of 25 m cells per vessel, against about 10⁵–10⁶ cells for a blind corridor search.

**Two-speed co-moving lens.** For focal cell c(t) = b_k(t) + **d** and channel position r_i, the delay is τ_i = |r_i − c|/v, with v ∈ {v_s, 1500 m/s}. The site interface-wave speed v_s(f) is typically 150–600 m/s, calibrated from ambient-noise cross-correlation and AIS ships of opportunity.
- **Low band (1–8 Hz, wavelength > 2.5× gauge):** coherent "magnetisation" m = |Σ exp j(φ_i − 2πfτ_i)|/N, with Rayleigh false-alarm probability exp(−N·m²).
- **Upper band (8–120 Hz):** envelope semblance S = (Σw_i·e_i(t+τ_i))² / (N·Σw_i²e_i²), with w_i the inverse noise variance.
- **Aperture:** channels within 3× cross-range, capped at 2 km.
- **Integration:** 30–120 s while the cell follows the Kalman-filtered hull track.

If AIS position uncertainty exceeds 25 m, the competent authority's base station raises the vessel's reporting rate (ITU-R M.1371 Messages 16/23). Placing the cell on the vessel's known side removes the left–right ambiguity of a straight cable. Vessels without AIS are first tracked acoustically from waterborne propeller tonals, then given the same dipole treatment.

**Dipole kinematics and nowcast.** Swinging at anchor is rotation about a fixed contact pole. Dragging is translation of both poles, with |**d**| conserved within ±20% and contact displacement above 20 m. Time-to-cable is T = d⊥/(ċ·n̂). Drag susceptibility is χ = F/H, with holding capacity H = η·W_a. Anchor weight W_a comes from equipment-number tables; η ≈ 3–10 by seabed type (estimate). χ is nowcast 30 minutes ahead by advecting wind onsets, observed as 0.5–5 Hz noise rises along the cable. This is a WOTAN-style proxy calibrated against weather-model output and a shore anemometer. A pre-drag advisory is issued when χ > 0.7. As F rises, κ rises and the spot tightens, so sensitivity grows exactly when drag risk grows.

**Alerting.**
- **T < 20 min:** operator and maritime authority notified.
- **T < 10 min:** addressed AIS safety text (Message 12) to the vessel's MMSI, plus a virtual aid-to-navigation (Message 21) at the predicted crossing.
- **T < 4 min:** DSC call and VHF voice from the coast station.
- **No AIS:** broadcast Message 14.
- **Closed loop:** the contact statistic must decay or translation stop within 2 minutes, otherwise escalate.

Optional embodiment (unverified): lock-in coherence between the hull's machinery line spectrum and the contact beam, since taut chain or warps may conduct hull vibration to the seabed. Chain slack may defeat this.

## Physics & Logical Feasibility
All sensing is conventional Rayleigh-backscatter strain measurement; pulse-rate and gauge limits are computed above. Wavelengths below about 2.5 gauge lengths are attenuated, hence envelope processing above 8 Hz. The von Mises density is the Gibbs stationary solution of an overdamped rotational Langevin equation. Real vessels also fishtail, so κ is fitted empirically and used only as a prior.

Gains follow from statistics. At a total false-alarm probability of 10⁻³, the threshold on N·m² is ln(trials/P_FA). It falls from 20.2 (5.8×10⁵ cells) to 14.8 (2.7×10³ cells for 50 vessels), about 1.35 dB. Incoherent integration from 2 s to 60 s adds roughly √30, or 7.4 dB (low-SNR estimate).

Warning time equals detection range over speed. 300 m at 0.3–1 m/s gives 5–17 minutes. Contact-detection range is unverified and site-dependent.

Literal magnetic sensing was rejected. A 20 t anchor gives a few hundred nT at 15 m (recalled from Breiner's magnetometer manual). Silica's Verdet constant of about 0.6 rad/(T·m) then yields only microradians.

## Implementation Readiness & Key Constraints
- **Months 0–6:** build two interrogators from telecom components (about $35k each, estimate). Write open-source focusing, tracking and alert software in Python/CUDA.
- **Months 6–12:** calibrate on a partner cable using AIS ships of opportunity and a chartered boat towing chain at known offsets.
- **Months 12–24:** shadow-mode operation, then live alerts once the maritime authority licenses transmissions.

Estimated budget is $215k: hardware and compute $80k, software labour $105k, sea trials $20k, AIS equipment and licensing $10k.

Dependencies are access to a spare fibre or approved wavelength, and cooperation of the authority that controls AIS base-station messages. Site velocity calibration is also needed. On repeatered systems, coverage ends at the first repeater.

## Utility & Purpose
Anchor and fishing strikes cause most subsea cable faults (ICPC statistics, recalled). For a single-cable island nation one cut means weeks of national isolation and a repair-ship bill far above this system's cost. The system gives the vessel's master a specific, actionable message: your gear is on the bottom, this far from a cable. It reaches the master minutes before contact and gives the operator an identified counterpart. Beneficiaries are island and coastal telecom operators, power-interconnector owners, maritime authorities, and crews who avoid fouled gear and liability.

## Potential Applications & Impact
Immediate uses are anchorage-adjacent cable landings, trawled shelf routes, inter-island power links with embedded fibre, and pipeline corridors with co-laid fibre. The vessel-locked lens generalises to any moving source with a known track. Examples are dredgers, cable-lay vessels, and gear-on-bottom compliance checks in protected seabed areas.

For research, the open implementation supplies labelled hull–gear dipole data, which is scarce. It also provides a cable-derived wind proxy for coastal nowcasting. Longer term, treating AIS, weather and fibre as one assimilated state may shift cable protection from forensic attribution towards routine preventive traffic service. That is the path meteorology took from observation to nowcast warnings. Insurers and regulators could reference alert logs when setting cable-protection-zone rules.

## Market/Adoption Feasibility (If Applicable)
Per-landing recurring cost is one interrogator, a GPU workstation and an AIS receiver, estimated at $40–45k. This is well below commercial DAS-plus-analytics offerings. No seabed work, cable modification or vessel-side equipment is needed. Alerts use existing ITU-R M.1371 messages and coast-station practice, so adoption depends on agreements, not new standards. The barriers are fibre access on systems with few pairs and authority approval for addressed AIS messages. Local expertise is a further barrier, which open software and regional shared operations centres could offset. Development-bank resilience funding is a plausible channel.

## Risk & Counterarguments
- **Range shortfall:** contact-detection range may be short in soft mud or over deeply buried cable, shrinking warning time for fast underway drags.
- **Prior mismatch:** unusual scope or strong fishtailing can defocus the lens. A fallback blind detector is retained.
- **Alert fatigue:** false alerts would erode trust; thresholds must be validated in shadow mode.
- **AIS weaknesses:** AIS can be absent or spoofed. Acoustic hull tracking mitigates this without eliminating it.
- **Lit-fibre coexistence:** needs supplier approval.
- **Legal:** only competent authorities may send base-station and aid-to-navigation messages.
- **Dual use:** DAS vessel tracking is sensitive; deployments need data-governance rules limiting use to civil safety.

## Open Questions & Future Research Directions
- What is the measured contact-detection range against sediment type, burial depth and gear type?
- Does chain or warp conduct machinery lines strongly enough for lock-in identity?
- How well does κ ∝ U² hold across hull classes?
- Can the 0.5–5 Hz wind proxy resolve squall fronts along a cable?
- Can repeater loopback paths or transponder polarisation data extend coverage or confirm contact beyond the first span?
- Will mariners respond to addressed messages, and should a dedicated application-specific AIS message for "gear on seabed near cable" be standardised?
- Can the dipole model extend to multi-anchor moorings and pair trawling?

## Novelty Threshold Justification
**Medium novelty.** DAS anchor and trawl detection, DAS–AIS correlation and alerting are published: [CableGuard](https://github.com/hedesiustefan/CableGuard), [association patterns including offset cases](https://arxiv.org/pdf/2607.02536), [ASN](https://www.asn.com/fiber-sensing/) and AP Sensing. Novelty is therefore not claimed for fusion itself. What is new relative to these, judged from retrieved summaries and not full texts:
1. AIS tracks as the steering prior for a co-moving, vessel-locked near-field focus.
2. A hull–contact dipole whose Langevin alignment under met-ocean forcing sets focal position and size.
3. A rotation-versus-translation discriminant for swing versus drag.
4. A fibre-derived wind-advection susceptibility nowcast.
5. Closed-loop alert confirmation.

## References & Prior Art Checks
Recalled, not retrieved:
- Lindsey, Dawe & Ajo-Franklin, Science 2019 (dark-fibre DAS, ocean dynamics).
- Williams et al., Nature Communications 2019 (microseisms on submarine fibre).
- Rivet et al., JASA 2021 (ship detection with DAS).
- Vagle, Large & Farmer, J. Atmos. Oceanic Technol. 1990 (WOTAN).
- Mardia & Jupp, Directional Statistics, 2000.
- ITU-R M.1371 (AIS messages).
- Breiner, Applications Manual for Portable Magnetometers, 1973.

**Prior art searched:**
1. "distributed acoustic sensing anchor dragging detection submarine cable AIS fusion early warning alert vessel". Used: [Springer fusion model](https://link.springer.com/article/10.1007/s44163-026-02461-z), [CableGuard](https://github.com/hedesiustefan/CableGuard), AP Sensing UDT 2025 paper, [SPIE vessel detection](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13679/3069866/AI-enabled-detection-of-vessels-in-distributed-acoustic-sensing-DAS/10.1117/12.3069866.short).
2. "AIS-aided beamforming distributed acoustic sensing submarine cable vessel tracking trawl seabed contact Scholte wave localization". Used: [ASN fibre sensing](https://www.asn.com/fiber-sensing/), [NTNU thesis](https://ntnuopen.ntnu.no/ntnu-xmlui/handle/11250/3150824?locale-attribute=en), [Sea-Scan](https://arxiv.org/pdf/2606.21326), [Marlinks-NS dataset](https://arxiv.org/pdf/2607.28306), [arXiv 2509.11614](https://arxiv.org/pdf/2509.11614).
3. "patent submarine cable protection DAS vibration AIS identify ship anchor position offset catenary transmit warning message to vessel". Used: [CN201698597U](https://patents.google.com/patent/CN201698597U/en), [arXiv 2607.02536](https://arxiv.org/pdf/2607.02536). No patent combining DAS, a catenary offset and vessel messaging was returned.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/vessel-locked-paramagnetic-dipole-focusing-of-cable-fibre-sensing-for-anchor-strike-warning)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-vessel-locked-paramagnetic-dipole-focusing-of-cable-fibre-sensing-for-anchor-strike-warning)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-vessel-locked-paramagnetic-dipole-focusing-of-cable-fibre-sensing-for-anchor-strike-warning)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Vessel-Locked-Paramagnetic-Dipole-Focusing-of-Cable-Fibre-Sensing-for-Anchor-Strike-Warning.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Vessel-Locked-Paramagnetic-Dipole-Focusing-of-Cable-Fibre-Sensing-for-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Vessel-Locked-Paramagnetic-Dipole-Focusing-of-Cable-Fibre-Sensing-fo.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/O118GXYQRmoroz9DDo2Xt9M5Or1EYFova9JjePwNBWc)
- [View Implementation Guide on Arweave](https://arweave.net/Vq9_RAfKWdwFyZohmPVWfNuT2-IjM9GCAQRWnUzNjTo)

**Suggested Citation:**
> Unpatentable.org (2026). *Vessel-Locked Paramagnetic Dipole Focusing of Cable Fibre Sensing for Anchor Strike Warning.* Defensive Publication Series.
> https://unpatentable.org/innovation/vessel-locked-paramagnetic-dipole-focusing-of-cable-fibre-sensing-for-anchor-strike-warning

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Critical Infrastructure Protection",
  "published": "2026-12-10",
  "arweave_main_tx": "O118GXYQRmoroz9DDo2Xt9M5Or1EYFova9JjePwNBWc",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Vq9_RAfKWdwFyZohmPVWfNuT2-IjM9GCAQRWnUzNjTo",
  "value_unlocked": "$27B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
