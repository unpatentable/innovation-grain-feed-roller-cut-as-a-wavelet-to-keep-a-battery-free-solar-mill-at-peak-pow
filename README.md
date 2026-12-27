# Grain Feed Roller Cut as a Wavelet to Keep a Battery-Free Solar Mill at Peak Power

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Agriculture & Food Systems](https://unpatentable.org/innovation/?domain=agriculture-food-systems)
**Subdomain:** [Decentralized Infrastructure](https://unpatentable.org/innovation/?domain=agriculture-food-systems&subdomain=decentralized-infrastructure)

---

### Why We Invented This Technology
Docket: open problem #12664 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
This solar mill has no battery, inverter or power converter. Three panels feed a brushed motor directly, and the grain itself does the power matching. The feed roller has deep and shallow pockets in the order + − − + − + + −, a wavelet that cancels steady sunlight and steady ramps. Each turn gently varies the load. The resulting voltage and current pattern shows whether to feed more or less, whether the hopper is empty, and whether the plates are dull. A concrete-filled car wheel is the flywheel. Estimated parts cost is $650–850, about half a comparable commercial solar mill, and local welders, motor rewinders and tyre shops can do most of the work.

## Background & Prior Work
The incumbent is the diesel mill. CLASP puts diesel milling at 0.14 kWh/kg, which is about $0.017/kg of fuel at an assumed $1.20/L. **Expected margin: this mill's equipment and spares cost about $0.006/kg, so diesel fuel alone costs nearly three times as much.**

Solar mills exist. REEEP lists Agsol's MicroMill at $1,500 as a stand-alone system. Battery-free mills also exist, but the ones found match power electronically, inside a motor drive or converter. Bux et al. (Cornell, 2006) measured how feed rate affects stone-mill power. A Nature Water desalination system varies water flow to follow the sun. The dP-P&O tracking method cancels linear light ramps with an extra electrical sample. None of these was found using patterned grain feed as both the tracking disturbance and the diagnostic signal.

## Competitive Landscape & Strategic Edge
Agsol sells a finished, efficient product, and variable-frequency-drive mills reuse pump electronics. Both treat grain flow as a nuisance and power electronics as the solution, so a failed board stops the business. The blind spot is that a direct-coupled motor already runs near the panel's best voltage if its torque follows the sun, and in a mill, torque follows feed. Grain waiting in the hopper also replaces the battery. The strategic edge is repair: the costly parts are commodity panels and a rewindable motor, the special part is a carved roller, and the mill still runs by hand setting if its microcontroller dies. Diesel mills remain faster at peak, typically 120–150 kg/h.

## Core Concept
**Inversion.** Conventional solar mills adjust electricity to suit the grain. This one adjusts grain to suit the electricity. Panel voltage at peak power changes little with sunlight, while current rises almost in proportion to it. A permanent-magnet motor's speed follows voltage and its torque follows current. Feeding grain in proportion to current therefore holds speed nearly constant and keeps the panels near peak power.

**Reference build (design estimates).**
- **Array:** three 550 W panels in series, about 113 V and 11.9 A in hot, strong sun.
- **Motor:** 180 V, 2.2 kW brushed permanent-magnet type, with constant Ke = 0.905 V·s/rad and resistance R ≈ 1 Ω. It runs at about 1,070 rpm (112 rad/s), coupled directly to the mill shaft.
- **Mill:** welded housing, 150–200 mm hardened attrition plates and a hand-screw gap.
- **Flywheel:** a 15-inch steel car wheel filled with about 43 kg of mesh-reinforced concrete, balanced at a tyre shop. Inertia J ≈ 1.0 kg·m².
- **Output:** at 45 Wh/kg, about 24 kg/h in strong sun and 110–125 kg on a clear 5.5 sun-hour day.

**Wavelet roller.** The roller is hardwood or food-grade plastic, 120 mm in diameter and 80 mm wide, with 16 slots, each 13 mm wide. Slots are grouped in pairs to form eight sectors. Deep (+) slots are 10.0 mm and shallow (−) slots 7.4 mm, giving about 15% more or less grain than average. The sector order is **+ − − + − + + −**. This is the eight-step Thue–Morse sequence, which is also a level-3 Haar wavelet packet with three vanishing moments. A brush levels the slots. The roller delivers about 109 g per turn and takes 16 s at full sun. A small gearmotor on its own 30 W panel turns it. Sector magnets and a Hall sensor report its position.

**Why three vanishing moments.** The flywheel integrates load into speed, which uses up one vanishing moment. The voltage response therefore resembles the integrated pattern, which still has two. The controller averages voltage V and current I over 16 half-sectors per turn and multiplies them by these integer weights:

φ = [1, 3, 3, 1, −1, −3, −3, −1, −1, −3, −3, −1, 1, 3, 3, 1]

These weights sum to zero against any constant or straight-line trend. The simpler + − − + feed pattern would lose ramp rejection after integration.

**Self-scaling.** The open-loop speed swing is Δω ≈ eΔm/(ωJ), where e is grinding energy per gram and Δm is the extra grain per sector. For 162 J/g and 2 g, it is about 3 rad/s, or 2.4 V. Sunlight does not appear in the equation. In weak sun the roller slows, stretching the wavelet in time without shrinking its signal. Analysis is indexed to roller position, so it stretches too. The active feed loop should reduce the swing to roughly 1.5–2 V.

**Control steps.**
1. **Fast feed rule, 10 times per second.** Feed (g/s) = k(I − I₀)(V/V\*)⁴, with k ≈ 0.62 g per A·s, I₀ ≈ 1 A for idle drag and V\* the target voltage. The fourth power is essential: feed proportional to current alone is unstable, with speed errors growing over about 10 s. With 1.5 s of grain delay, linear analysis gives a damping ratio near 0.65.
2. **Once per turn,** compute a_V = Σφ·V and a_I = Σφ·I, starting the window one to three half-sectors late to match grain delay. Set this delay at commissioning by maximising |a_V|.
3. **Peak-power test.** Calculate γ = 1 + (V̄/Ī)(a_I/a_V), using turn averages V̄ and Ī and limiting γ to ±1. Positive γ means voltage is too low.
4. **Trim.** V\* ← V\*(1 + 0.02γ), kept within 90–128 V. Skip the update if roller speed changed by more than 20%, or if the φ-fit leaves a large residual, as at sharp cloud edges.
5. **Cloud or choke.** Take Haar differences of V and I at 0.4, 0.8 and 1.6 s. If both fall, it is a cloud and the feed rule responds. If voltage falls more than 5 V while current holds or rises, the mill is overloaded, so stop the roller until voltage recovers.

**Diagnosis from the same signal.** Motor speed is ω = (V − diode drop − RI)/Ke, and load torque is KeI − J·dω/dt. Projecting load power onto the original roller pattern gives marginal grinding energy, e_m. Average shaft power divided by feed gives total energy, e_avg.

| Reading | Likely cause | Action |
|---|---|---|
| Pattern below 25% of normal, voltage rising | Empty or bridged hopper | Stop mill |
| e_m 25% above reference | Dull plates, damp grain or tight gap | Check in that order |
| e_m well below reference | Gap too wide, coarse flour | Tighten gap |
| e_avg up, e_m steady | Dry bearing or rubbing plates | Grease, align |

The reference is recorded from an approved flour sample. Readings are compared only at similar roller speeds, because grain delay weakens the pattern when the roller turns quickly. Three lamps show the result.

**Stopping and fallback.** A series diode isolates the motor, and a 200 V transistor upstream of it short-circuits the array, which panels tolerate. This stops drive power without breaking a DC arc. It trips when the hopper is empty or above 135 V for 3 s. A manual DC isolator is also fitted. If the controller fails, a switch connects the feed motor across a resistor-loaded 30 W panel, making feed roughly follow sunlight. The operator trims it to keep a voltmeter needle in the upper green band, just above peak-power voltage, where direct coupling is naturally stable. Automatic trips are lost in this mode, so the mill must be attended.

## Physics & Logical Feasibility
At strong sun, 113 V × 11.9 A gives 1.34 kW. Winding loss is about 0.14 kW and idle drag about 0.1 kW, leaving 1.1 kW for grinding. At 45 Wh/kg this gives 24 kg/h. The assumed energy lies inside the 28–55 Wh/kg implied by a 2020 Agsol pilot.

The flywheel stores 6.2 kJ. Slowing to 60% speed releases 4.0 kJ, enough to clear 10–20 g of grain needing 1.6–3.2 kJ. At the worst no-load speed of about 1,560 rpm, calculated concrete stress is about 1.8 MPa, below typical 2.5 MPa tensile strength, and the steel rim adds containment.

Key assumptions are dry grain (about 13% moisture or less), consistent slot filling and grain delay near 1.5 s. The control analysis is linear and has not been simulated or tested.

## Implementation Readiness & Key Constraints
All parts exist today. A sensible human-led programme, with estimated durations, is:
1. **Months 0–4:** bench-test the roller, motor and flywheel; measure grain delay, slot filling and stability.
2. **Months 4–10:** build five mills in Senegalese workshops and test millet and maize flour for particle size and iron.
3. **Months 10–24:** run 30–50 mills with women millers and train women and youth technicians.
4. **Years 2–4:** publish drawings, roller templates, code and repair cards; expand through workshops.

Estimated cost is under $1.5 million. The main dependencies are reliable motor supply, food-safe roller material and accurate drilling of the flywheel hub. Each workshop needs a welder, drill press, multimeter, scale and access to a tyre balancer. Calibration means weighing ten roller turns per grain type.

## Utility & Purpose
The mill serves women-run micro-businesses that lose income to fuel bills and broken equipment. One unit suits a neighbourhood miller handling about 100 kg daily. Busier shops can add identical units, which also prevents one fault from closing the business. The energy reading gives an operator a repeatable way to set the plate gap, supporting the consistent texture that shops and exporters require. Quality also depends on grain cleaning, a removable magnet to catch plate metal, a 0.5 mm sieve and sealed packing, all included in the build guide. Technicians receive a likely fault rather than a dead machine, so they can bring the right part.

## Potential Applications & Impact
The same method suits other sun-following machines where material feed sets motor load, including rice hullers, groundnut shellers, feed grinders, oil presses and cassava graters. Each would need its own slot sizes and measured delay. The roller could also be fitted to existing direct-drive solar mills as a retrofit.

As an enabling technology, it shows that a cheap mechanical part can carry a test signal usually created by power electronics. Researchers could use it to log grinding energy in the field without a torque meter. If widely adopted, it could shift part of the solar equipment market from sealed imported boxes to machines understood and maintained locally. Lower milling costs could also encourage processing millet near where it is grown.

## Market/Adoption Feasibility (If Applicable)
Estimated parts cost is $330–450 for panels, $120–180 for the motor, $115–130 for the mill and flywheel, and $85–90 for feed, controls and wiring: $650–850 in total. Workshop labour and margin are extra and need local quotes. A $750 mill used for five years with $60 of annual spares costs about $0.006/kg at 34 tonnes per year, excluding operator labour. No factory or custom tooling is required. Leasing or savings-group finance would help buyers, since upfront cost remains a barrier. Slower peak output is the main sales obstacle, best handled by drop-off milling and selling packaged flour.

## Risk & Counterarguments
Maize may fill shallow slots unevenly, weakening the pattern; averaging several turns or using wider slots is the first remedy. Damp grain can imitate dull plates. Long cloudy spells stop production, so shops need flour stock or backup milling. A critic may say a standard solar drive is simpler. It is, where drives are affordable and replaceable, and field trials should compare both. The array can reach about 148 V DC, requiring earthing, covered terminals and trained installers. The flywheel needs a full steel guard and overspeed proof test. Plate wear can add iron to flour, so testing and national food-contact rules apply. Brushes also need periodic replacement.

## Open Questions & Future Research Directions
Priority questions are how grain delay changes with grain type, plate gap and moisture; whether 15% modulation is the best compromise between signal and flour consistency; and how closely marginal grinding energy tracks particle size. Trials should compare energy captured against a converter-based tracker on cloudy days. Hammer mills deserve testing because screens control particle size, although their higher idle losses may hurt weak-sun output. Another path is using different wavelet orders on neighbouring mills sharing one array, so each machine's signal can be separated. Locally cast mineral grinding stones could remove metal wear, but need grit, chromium and food-safety testing first.

## Novelty Threshold Justification
**Medium Novelty.** The components and basic mathematics are known, and direct-drive solar milling is established. The nearest milling precedents are [battery-free direct-drive mills](https://www.notechmagazine.com/2014/04/solar-powered-grain-mill.html) and [feed-versus-power measurements](https://ecommons.cornell.edu/bitstream/handle/1813/10537/FP%2006%20002%20Bux%20final%2022March2006.pdf;sequence=1). The nearest control precedents are [dP-P&O](https://oa.upm.es/86522/1/9926429.pdf) and [flow-commanded desalination](https://www.nature.com/articles/s44221-024-00314-6). The new element is a feed roller whose pocket volumes physically encode a wavelet with three vanishing moments, chosen so ramp rejection survives flywheel integration. Its grain pulses find peak power without a converter and diagnose the mill. The limited search found no match, but cannot prove that none exists.

## References & Prior Art Checks
Findings come from search extracts, not full-document review.
- [Agsol/REEEP fact sheet](https://reeep.org/wp-content/uploads/2024/11/SOARING-fact-sheet-grain-milling.pdf)
- [CLASP solar milling requirements](https://www.clasp.ngo/wp-content/uploads/2021/01/SolarMilling_Market-Requirements.pdf)
- [Agsol pilot, 2020](https://e4sv.org/wp-content/uploads/2020/12/2.2kW-Solar-Powered-3-phase-Agsol-Hammer-Milling-Machine-%E2%80%93-Pilot-Study-Results.docx.pdf)
- [Renewable World solar mill](https://renewable-world.org/wp-content/uploads/2025/07/Solar-Mill-Fact-Sheet.pdf)
- [Converter-tracked mill](https://link.springer.com/article/10.1007/s13369-025-10540-z)
- [Sera et al., P&O and INC](https://www.researchgate.net/publication/259786609_On_the_Perturb-and-Observe_and_Incremental_Conductance_MPPT_Methods_for_PV_Systems)

**Prior art searched:**
1. "solar photovoltaic direct drive grain mill battery-free feed rate control maximum power point tracking by varying grain feed to motor patent". Used: Nature Water, Bux et al., No Tech Magazine, Renewable World, Springer.
2. "MPPT perturbation sequence orthogonal to irradiance ramp drift Walsh OR Thue-Morse OR wavelet pattern load modulation photovoltaic perturb and observe". Used: UPM evaluation, Sera et al.
3. "solar grain mill price throughput kg per hour Agsol MicroMill Efficiency for Access solar milling cost diesel hammer mill Africa". Used: REEEP, CLASP, Agsol pilot.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/grain-feed-roller-cut-as-a-wavelet-to-keep-a-battery-free-solar-mill-at-peak-power)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-grain-feed-roller-cut-as-a-wavelet-to-keep-a-battery-free-solar-mill-at-peak-power)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-grain-feed-roller-cut-as-a-wavelet-to-keep-a-battery-free-solar-mill-at-peak-power)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Grain-Feed-Roller-Cut-as-a-Wavelet-to-Keep-a-Battery-Free-Solar-Mill-at-Peak-Power.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Grain-Feed-Roller-Cut-as-a-Wavelet-to-Keep-a-Battery-Free-Solar-Mill-a.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Grain-Feed-Roller-Cut-as-a-Wavelet-to-Keep-a-Battery-Free-Solar-Mill.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/dLsSQtCbz5iBWTIfW6EQRgpOwec7RRzY9-HqFvO5vrs)
- [View Implementation Guide on Arweave](https://arweave.net/GPsEHm02Q6ZwlIjETNXmsaxCgmqjkrmnT59U6IKuibA)

**Suggested Citation:**
> Unpatentable.org (2026). *Grain Feed Roller Cut as a Wavelet to Keep a Battery-Free Solar Mill at Peak Power.* Defensive Publication Series.
> https://unpatentable.org/innovation/grain-feed-roller-cut-as-a-wavelet-to-keep-a-battery-free-solar-mill-at-peak-power

---

```json
{
  "domain": "Agriculture & Food Systems",
  "subdomain": "Decentralized Infrastructure",
  "published": "2026-12-27",
  "arweave_main_tx": "dLsSQtCbz5iBWTIfW6EQRgpOwec7RRzY9-HqFvO5vrs",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "GPsEHm02Q6ZwlIjETNXmsaxCgmqjkrmnT59U6IKuibA",
  "value_unlocked": "$0.17B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
