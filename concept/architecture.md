# Next-Generation Power System Architecture

## The Problem

The current electrical grid was designed around assumptions that no longer hold:

- **Centralized generation** — a few massive plants feeding outward
- **One-way power flow** — generator → transmission → distribution → consumer
- **Synchronous AC** as the universal transport layer
- **Demand follows supply** — managed by dispatchable fossil generation
- **The utility is the sole operator**

Every "smart grid" modernization effort is essentially duct-taping new realities onto an 1890s topology. The result is a system that is fragile, inefficient, and structurally resistant to the technologies that could replace it.

This document describes what a power system would look like if designed from scratch today.

---

## Core Design Principles

1. **Mesh over hierarchy** — No single point of failure, no hub-and-spoke dependency
2. **DC-native** — Match the transport layer to actual loads, not legacy generators
3. **Storage is structural** — Not a bolt-on, but a foundational layer at every scale
4. **Software-defined** — Routing, switching, and market clearing happen in code, not in mechanical relays and regulatory filings
5. **Economically open** — Anyone can generate, store, and sell; the grid is a marketplace, not a supply chain
6. **Resilience through isolation** — Faults are contained locally; cascading failures are architecturally mitigated to the microgrid boundary

---

## Applicable Standards and References

This architecture builds on and extends existing standards work. These are not aspirational — they are the engineering foundation:

| Standard | Scope | Relevance |
|----------|-------|-----------|
| **IEEE 2030** (2011, rev. 2023) | Smart grid interoperability reference model | Defines the three-perspective framework (power, communications, IT) that this architecture implements natively |
| **IEEE 2030.7** (2017) | Microgrid controller specification | Establishes the control hierarchy (primary/secondary/tertiary) used in Layer 4 |
| **IEEE 2030.10** (in development) | DC microgrids for commercial buildings | Directly covers the DC distribution layer described here |
| **IEEE 1547** (2018, rev. 2024) | Distributed resource interconnection | Defines the electrical interface requirements for connecting generation/storage to the grid. The Right to Interconnect (see Legal Framework) codifies expedited compliance with this standard |
| **IEEE 946** (2020) | DC auxiliary power systems | Covers DC system design, protection, and grounding for stationary applications |
| **IEC 61850** | Communication networks and systems for power utility automation | The protocol foundation that the Common Interoperability Protocol (CIP) extends for device-to-device and device-to-market communication |
| **EMerge Alliance 380V DC** | DC power distribution in commercial buildings | Specifies the 380V DC bus standard used in this architecture for commercial distribution |
| **EMerge Alliance 24V DC** | Occupied space DC standard | Low-voltage DC distribution for lighting and plug loads |
| **NIST SP 1108** | NIST Framework and Roadmap for Smart Grid Interoperability | Provides the conceptual architecture for smart grid interoperability that this system implements |
| **NISTIR 7628 Rev. 1** | Guidelines for Smart Grid Cybersecurity | Cybersecurity framework referenced in Layer 4 and the Legal Framework |
| **UL 1741** | Inverters, converters, controllers for DER | Safety certification standard for power conversion equipment at converter nodes |

---

## Layer 1: Generation — Hyperlocal + Meshed

### Design

- Every building, block, and district is a generation node — solar, small wind, geothermal where available, small modular reactors (SMRs) for dense baseload.
- No single point of failure. No 500-mile transmission lines losing 6–8% to resistive losses (per EIA data, average US transmission and distribution losses were 5.5% in 2022, with some corridors exceeding 10%).
- Large generation facilities still exist but participate as **peers in a mesh**, not as the origin point of a hierarchical tree.

### Key Differences from Today

| Current Model | New Model |
|---------------|-----------|
| ~7,300 utility-scale plants serve 330M people (EIA-860, 2023) | Millions of generation nodes across every scale |
| Generation sited by fuel access and cooling water | Generation sited by load proximity |
| 20–40 year planning/build cycles | Modular, incremental deployment |
| Stranded asset risk from capital concentration | Distributed capital, distributed risk |

### Generation Mix by Context

- **Urban/suburban**: Rooftop and facade solar, building-integrated PV (BIPV), micro-wind, waste heat recovery via organic Rankine cycle (ORC)
- **Industrial/campus**: Combined heat and power (CHP), SMRs (NRC-licensed, see Legal Framework §8), concentrated solar thermal
- **Rural**: Utility-scale wind and solar, agrivoltaics, biomass gasification
- **Baseload anchor**: SMRs (NuScale VOYGR, GE-Hitachi BWRX-300, or equivalent NRC-certified designs) and geothermal where geology permits

### Capacity Sizing Principle

Each microgrid is sized to meet **at minimum 100% of its average load** from local generation, with storage covering the gap between average and peak. This is not a theoretical target — it is an engineering requirement for islanding capability. Microgrids that cannot self-sustain during an island event are not certified (see Legal Framework, Microgrid Certification Tiers).

---

## Layer 2: Distribution — DC Microgrids Federated into a Macro-Mesh

### The Case for DC

Most modern loads are natively DC:
- Electronics and computing (100% DC internally)
- LED lighting (DC internally, currently fed through AC-DC driver)
- Electric vehicle charging (DC fast charging is already DC-to-DC; Level 2 AC charging includes an onboard AC-DC converter)
- Variable-frequency motor drives (rectify AC to DC internally, then invert back to variable AC)
- Battery storage — charge and discharge are inherently DC processes

The current system generates AC, transmits AC, distributes AC, then converts to DC at every device. Each AC-DC conversion loses **5–15%** depending on the power supply quality (high-efficiency server PSUs achieve 94–96%; cheap consumer adapters may lose 15–20%). A DC-native local distribution layer eliminates millions of redundant conversions.

**Honest caveat**: AC retains advantages for long-distance, high-voltage transmission. Transformers (AC-only devices) are cheap, efficient (>99%), and mature. HVDC transmission is more efficient over long distances but requires expensive converter stations at each end. This architecture uses DC for **local distribution** (under 10 miles) and is agnostic about the long-distance backbone — HVDC where economically justified, existing AC transmission where it works.

### DC Voltage Standards

Per the EMerge Alliance and IEEE 946:

| Application | Nominal Voltage | Tolerance | Standard |
|-------------|----------------|-----------|----------|
| Occupied-space (lighting, plug loads) | 24V DC | ±10% | EMerge Alliance Occupied Space |
| Residential distribution | 48V DC | ±10% | Developing (IEEE 2030.10) |
| Commercial building backbone | 380V DC | ±5% (361V–399V) | EMerge Alliance 380V DC |
| Industrial / campus distribution | 750V DC | ±5% | IEC 60038, IEEE 946 |
| Inter-microgrid / converter node | 1500V DC | ±5% | IEC 62109, under development |

**Power quality specifications** (per EMerge Alliance 380V DC standard):
- Voltage ripple: ≤2% peak-to-peak at nominal
- Transient overvoltage: ≤120% of nominal for <10ms
- Steady-state voltage regulation: ±5% of nominal at point of connection
- Inrush current limiting: mandatory for all connected loads

### Microgrid Architecture

Each neighborhood, campus, or district operates as a **self-sufficient microgrid**:

- Internal distribution on DC at voltage levels appropriate to the loads served
- Local generation and storage sufficient to operate independently (see Capacity Sizing Principle above)
- Can **island itself** from the wider network and continue operating during external faults
- Manages its own voltage regulation, power quality, and fault protection
- Implements the Common Interoperability Protocol (CIP) for all device communication

### Macro-Mesh Interconnection

Microgrids interconnect via **converter nodes** (DC-DC or DC-AC-DC) into a regional mesh:

```
[Microgrid A] ←→ [Converter Node] ←→ [Microgrid B]
         380V DC         ↕            750V DC
                  [Converter Node]
                         ↕
                  [Microgrid C] ←→ [Converter Node] ←→ [Regional Backbone]
                       48V DC                              1500V DC or HVAC
```

This is directly analogous to internet architecture:
- Microgrids = autonomous systems (AS)
- Converter nodes = peering points / internet exchange points (IXPs)
- Regional backbone = tier-1 transit providers
- Power routing = BGP-like protocol for energy flow (implemented in the CIP)

**Bidirectional flow is the default**, not an afterthought bolted onto a one-way system.

### Converter Node Specifications

Per the Legal Framework (§2.2) and IEEE/UL standards:

- **Conversion efficiency**: ≥97% at rated load (achievable with modern SiC/GaN power electronics)
- **Bidirectional power flow**: full rated capacity in both directions
- **Fault isolation**: interrupt faults within 1ms (solid-state DC breakers)
- **Metering**: bidirectional, revenue-grade (ANSI C12.20 accuracy class 0.2)
- **Communication**: CIP-compliant, sub-100ms latency for control signals
- **Physical**: weatherized enclosure (NEMA 3R minimum), pad-mounted or pole-mounted, designed for 25-year service life

### Software-Defined Routing

- Converter nodes can reroute power around faults in **milliseconds**, not hours
- Topology is reconfigurable in software — no truck rolls to change power flow paths
- Load balancing across multiple paths, analogous to packet switching
- Congestion management through economic signals (price rises on congested paths)
- **Fail-safe design**: If communication with the routing controller is lost, converter nodes default to **local autonomous operation** — they continue serving their connected microgrids based on local voltage and current measurements. No communication dependency for basic power delivery.

---

## Layer 3: Storage — Distributed and Layered by Time Horizon

Storage is not an add-on. It is **structural infrastructure** at every layer, analogous to caching in internet architecture.

### Time-Horizon Layering

| Time Scale | Technology | Location | Function | Round-Trip Efficiency | Energy Density (Wh/L) | Current $/kWh | Projected $/kWh (2035) |
|------------|-----------|----------|----------|----------------------|----------------------|--------------|----------------------|
| **ms–seconds** | Supercapacitors (EDLC) | Every converter node | Voltage smoothing, fault ride-through | 95–98% | 5–15 | $10,000–20,000/kWh | $5,000–8,000/kWh |
| **seconds–minutes** | Li-ion battery buffers (LFP) | Every generation/load node | Frequency regulation, virtual inertia | 92–96% | 200–400 | $130–180/kWh | $60–80/kWh |
| **Hours (2–6h)** | Li-ion (LFP) / Na-ion batteries | Microgrid level | Daily cycling, peak shaving | 90–95% (LFP), 85–90% (Na-ion) | 200–400 (LFP), 150–250 (Na-ion) | $130–180 (LFP), $80–120 (Na-ion) | $50–70/kWh |
| **Hours (6–12h)** | Iron-air batteries (Form Energy) | Microgrid/district level | Extended duration, multi-day bridge | 45–50% | 50–100 | $20–50/kWh (projected) | $10–25/kWh |
| **Days–weeks** | Flow batteries (vanadium redox, zinc-bromine) | District/community level | Weather event ride-through, multi-day balancing | 65–80% | 15–40 | $200–400/kWh | $100–150/kWh |
| **Weeks–months** | Compressed air (CAES), gravity (Energy Vault) | Regional level | Seasonal shoulder periods | 50–70% (CAES), 80–85% (gravity) | Site-dependent | $50–150/kWh (CAES) | $30–80/kWh |
| **Seasonal** | Green hydrogen / ammonia | Regional/national | Winter heating, industrial process heat, long-duration backup | 30–40% (H2 round-trip), 25–30% (NH3) | 500–600 (liquid H2) | $500–1,000/kWh equiv. | $150–300/kWh equiv. |

*Note: $/kWh figures are for installed system cost (not just cell cost). Projections based on learning curves from Bloomberg NEF, NREL ATB 2024, and Lazard LCOS 2024.*

### Why Layering Matters

The current grid has almost **zero storage** — it relies on the rotational inertia of spinning turbines for second-to-second stability, and on dispatchable fossil generation for everything longer. When you remove fossil generation, you must replace not just the energy but the **stability services** it provided for free.

A layered storage architecture provides:
- **Inertia replacement**: Supercapacitors and batteries respond in milliseconds (faster than any turbine). Grid-forming inverters synthesize the inertial response digitally (per IEEE 2800-2022).
- **Arbitrage**: Buy cheap surplus, sell during scarcity — the economic engine that makes storage self-financing. LFP batteries are already profitable for daily arbitrage in most US markets at current prices.
- **Resilience**: Each microgrid can ride through faults independently, drawing on its own storage stack.

### Storage Sizing Requirements by Microgrid Tier

| Tier | Minimum Storage Duration | Minimum Storage Capacity | Purpose |
|------|-------------------------|------------------------|---------|
| Tier 1 (Residential, <100kW) | 4 hours at average load | 20% of daily consumption | Islanding through typical utility outage |
| Tier 2 (Community, 100kW–10MW) | 8 hours at average load | 35% of daily consumption | Ride-through of extended outage |
| Tier 3 (District, >10MW) | 24 hours at average load | 100% of daily consumption | Full black start capability, extended autonomous operation |

---

## Layer 4: Control — Market-Based, Autonomous, Software-Defined

### Agent-Based Architecture

Every device on the grid — every solar panel, battery, water heater, EV charger, HVAC unit — is an **autonomous economic agent** with a simple objective function:

- **Generators**: Sell energy when price exceeds marginal cost of production
- **Loads**: Buy energy when price is below willingness-to-pay (set by consumer or automated)
- **Storage**: Buy low, sell high, respect state-of-charge constraints and cycle life optimization
- **Converter nodes**: Route power along lowest-cost paths, collect regulated congestion fees

This is a **transactive energy** architecture, consistent with the GridWise Architecture Council's transactive energy framework and the DOE's Transactive Energy Challenge.

### Distributed Optimization

The market-clearing problem is solved using **distributed optimization algorithms**, not central dispatch:

- **Alternating Direction Method of Multipliers (ADMM)**: Decomposes the global optimization problem into local subproblems that each agent solves independently. Agents exchange price signals (dual variables) through the CIP. Provably converges to the global optimum under convex conditions (Boyd et al., 2011).
- **Consensus-based dispatch**: For real-time balancing within a microgrid, agents use consensus protocols to agree on a common marginal price without a central coordinator. Each agent adjusts its output/consumption until local supply equals local demand at the consensus price.
- **Fallback hierarchy**: If distributed optimization fails to converge (non-convex conditions, communication failure), the microgrid controller (IEEE 2030.7 tertiary control) steps in as a local dispatcher. This is the exception, not the rule.

### Communication Infrastructure Requirements

The control layer requires a communication network with specific performance characteristics:

| Function | Latency Requirement | Bandwidth | Reliability | Protocol |
|----------|-------------------|-----------|-------------|----------|
| Fault detection/isolation | <1ms | Low (kilobits) | 99.999% | Hardwired or dedicated fiber |
| Voltage/frequency regulation | <10ms | Low | 99.99% | CIP over dedicated network |
| Market clearing (intra-microgrid) | <100ms | Medium (megabits) | 99.9% | CIP over local network |
| Market clearing (inter-microgrid) | <1 second | Medium | 99.9% | CIP over mesh network |
| Metering/settlement | <5 minutes | Low | 99% | CIP over any available network |
| Firmware updates/config | Best effort | High (gigabits for updates) | 99% | CIP over any available network |

**Critical design requirement**: Fault detection and voltage regulation **must not depend on external communication**. These functions use local measurements and hardwired signals. The communication network is required only for economic optimization and market operation. If the entire communication network fails, every microgrid continues to operate autonomously using local droop control and pre-programmed setpoints. Power stays on. Markets stop clearing temporarily. This is acceptable.

### Real-Time Local Markets

- Markets clear at the **microgrid level** at intervals of 1–5 minutes (goal: sub-minute as communication infrastructure matures)
- Your water heater bids for cheap electrons at 2am
- Your EV battery sells back during the 6pm peak
- Your solar panels sell surplus to your neighbor's AC unit at noon
- All automated — no human intervention required
- Consumer-facing interface is simple: set a monthly budget and comfort preferences, the agent handles the rest

### Fault Management

- **Solid-state DC circuit breakers** (SiCB or GaN-based) interrupt faults in **microseconds** (vs. ~50ms for AC mechanical breakers and ~3–5ms for AC solid-state breakers)
- Faulted microgrid islands itself automatically via the converter node
- Adjacent microgrids detect the topology change through loss of power flow and voltage deviation, then reroute around the fault
- Cascading failures are **architecturally mitigated to the microgrid boundary** — a fault in one microgrid cannot propagate through a converter node because the converter node is an active power electronics device that controls power flow, not a passive conductor
- **Remaining edge case**: A coordinated failure of multiple converter nodes in a region could isolate microgrids from each other (though each would continue operating independently). This is mitigated by mesh redundancy — each microgrid should connect to at least 2 converter nodes via independent paths.
- The 2003 Northeast blackout (50M people, $6B in damages, caused by a software bug in one utility's alarm system cascading through synchronously connected AC systems) could not propagate in this topology because the converter nodes decouple the systems.

### Grounding and Safety

DC distribution introduces grounding challenges that differ from AC systems:

- **Grounding scheme**: IT (isolated terra) grounding for the DC distribution bus, with insulation monitoring. This is the recommended approach per IEEE 946 for DC systems because:
  - A single ground fault does not create a fault current path (no immediate hazard)
  - The insulation monitor detects the first fault and alerts for repair
  - A second ground fault creates a detectable and clearable fault
  - This provides higher reliability than TN (grounded) systems where a single fault immediately trips a breaker
- **Arc flash**: DC arcs are more hazardous than AC arcs because they do not self-extinguish at a current zero crossing (AC crosses zero 120 times per second at 60Hz; DC never does). Mitigation:
  - Arc-fault circuit interrupters (AFCIs) are mandatory on all DC branch circuits (per NEC Article 690.11 for PV systems, extended to all DC distribution)
  - Solid-state breakers provide <1ms interruption, limiting arc energy
  - Lower distribution voltages (48V residential) are below the arc-sustaining threshold for most gap distances
  - 380V commercial systems require additional arc containment per IEEE 1584 (adapted for DC)
- **Touch safety**: 48V DC is below the 60V DC threshold generally considered hazardous for dry contact (IEC 60479-1). 380V DC systems require the same protection as AC systems: GFCIs (adapted for DC), insulated enclosures, restricted access panels.

---

## Layer 5: Economics — Energy as a Protocol

### The Utility Becomes Infrastructure

| Current Role | New Role |
|-------------|----------|
| Vertically integrated monopoly (generation + transmission + distribution + retail) | **Infrastructure Co**: maintains physical mesh, converter nodes, backbone |
| Guaranteed rate-of-return on capital assets | **Market Co**: runs the clearing mechanism, ensures fair access |
| Profit motive: more infrastructure = more profit | Profit motive: network uptime, throughput, and reliability |
| 30-year asset planning | Continuous incremental upgrades |

### Open Market Participation

- Anyone can generate, store, and sell energy (Right to Generate — see Legal Framework §1.1.2)
- Interconnection is a **right**, not a privilege requiring years of utility studies (Right to Interconnect — see Legal Framework §1.1.3)
- The grid is a **protocol** — like HTTP for the web — not a proprietary service
- Innovation happens at the edge, not at the center

### Investment Model

- Shifts from billion-dollar central plants (30-year payback, stranded asset risk) to **modular, incrementally deployable units**
- A neighborhood can bootstrap its own microgrid for the cost of a few houses' worth of solar + storage
- Capital follows demand, not 20-year regulatory forecasts
- Failed experiments are cheap; successful ones scale organically
- Microgrid Investment Tax Credit (30%) + accelerated depreciation (5-year MACRS) make the economics work today for most commercial applications and within 3–5 years for residential (see Legal Framework §6.1.1)

---

## The Internet Analogy

This is the right mental model:

| Old Grid | Old Internet | New Grid |
|----------|-------------|----------|
| Central power plant | Mainframe / central server | Distributed generation mesh |
| One-way transmission lines | Dedicated leased lines | Bidirectional DC mesh |
| Utility monopoly | Telco monopoly (Ma Bell) | Open protocol + competing providers |
| Mechanical relay switching | Circuit switching | Software-defined power routing |
| Cascading blackouts | Single point of failure | Microgrid-boundary fault isolation |
| 30-year planning cycles | 5-year product cycles | Continuous modular deployment |
| Ratepayer-funded capital | Taxpayer-funded infrastructure | Market-funded with infrastructure commons |

The internet didn't win by upgrading the telephone network. It replaced the architecture. Power needs the same shift.

---

## Known Challenges and Open Questions

This architecture is technically feasible with today's technology, but several challenges require honest acknowledgment:

### DC Protection at Distribution Voltages

Solid-state DC circuit breakers exist but are **expensive** ($5,000–$20,000 per unit for 380V/100A class, vs. $50–$200 for equivalent AC breakers) and have **limited fault current ratings** (typically 10–50kA, which may be insufficient for some fault scenarios near large generation sources). Costs are declining rapidly with SiC/GaN semiconductor maturity, but this is currently the single largest cost premium of DC over AC distribution. The crossover point — where the savings from eliminating AC-DC conversions exceed the cost of DC protection — is projected for 2028–2032 for commercial buildings (NREL, 2024).

### Interoperability Between DC Voltage Levels

A building with 48V residential, 380V commercial, and 750V industrial buses requires DC-DC converters at each voltage boundary. These converters add cost and introduce (small) losses. The CIP must define standard interfaces at each voltage level to prevent proprietary fragmentation. This is an active area of standards development (IEEE 2030.10).

### Retrofitting Existing Buildings

New construction can be designed for DC distribution at marginal cost. Retrofitting existing buildings is expensive — it means rewiring, which for a typical commercial building costs $15–30/sq ft. The transition strategy is:
1. New construction is DC-native from day one
2. Existing buildings add DC buses incrementally (starting with lighting and HVAC, which are the largest loads)
3. AC-DC converter panels at the building entrance allow existing AC wiring to coexist with new DC circuits during transition

### The Black Start / Bootstrap Problem

How does a microgrid start from zero if there's no AC grid to sync to? This is a solved problem for battery-based systems — a battery inverter operating in **grid-forming mode** (per IEEE 2800-2022) establishes the voltage and frequency reference, and other sources sync to it. The challenge is sequencing: the grid-forming inverter must start first, then other sources connect one by one. IEEE 2030.7 covers the control sequence. Tier 3 microgrids are required to demonstrate black start capability as a certification requirement.

### Regulatory and Insurance Unfamiliarity

Building inspectors, fire marshals, and insurance underwriters have decades of experience with AC systems and very little with DC distribution. The Legal Framework addresses this with:
- Federal microgrid certification that preempts inconsistent local codes
- Mandated insurance coverage (insurers may not exclude microgrid equipment)
- Training programs funded by the Microgrid Deployment Fund

### Workforce Training

There are approximately 740,000 licensed electricians in the US (BLS, 2023). Nearly all are trained exclusively in AC systems. DC distribution requires different skills: different fault characteristics, different grounding practices, different safety procedures (DC arc flash is more dangerous). The transition requires:
- Updated NEC training curricula (NEC Article 690 for PV and Article 480 for batteries already cover some DC; needs expansion)
- Apprenticeship programs funded by the Workforce Transition Fund
- Manufacturer certification programs for specific equipment

---

## Transition Engineering: Getting from Here to There

You cannot rip out the existing AC grid and replace it overnight. The transition is incremental, and the architecture is designed to support **AC/DC hybrid operation** at every stage.

### AC/DC Hybrid Architecture

During transition, every microgrid interfaces with the existing AC grid through a **bidirectional AC-DC converter** at the point of common coupling (PCC):

```
[Existing AC Grid] ←→ [AC-DC Converter (PCC)] ←→ [DC Microgrid Bus]
     120/240V AC           Bidirectional              380V DC
     60Hz                  Grid-following
                           or grid-forming
```

- In **grid-following mode**: The converter syncs to the AC grid, imports/exports power as directed by the microgrid controller. The microgrid looks like a single load or generator to the AC grid. This requires no changes to the existing AC grid infrastructure.
- In **grid-forming mode** (islanded): The converter disconnects from the AC grid and the microgrid operates independently. The battery system establishes the DC bus voltage reference.
- **Seamless transfer**: Modern inverters can switch between grid-following and grid-forming modes in <20ms (per IEEE 1547-2018 ride-through requirements). Loads experience no interruption.

This means every microgrid built today can connect to the existing AC grid while also being ready for the future DC mesh. No stranded investment. No chicken-and-egg problem.

### Incremental Deployment Path

**Stage 1 — Island microgrids** (Years 0–5): Individual buildings and campuses deploy DC microgrids with AC grid connection at the PCC. Each operates as an island that can import/export from the AC grid. No inter-microgrid DC connections yet.

**Stage 2 — Microgrid clusters** (Years 3–8): Adjacent microgrids connect to each other through converter nodes. Small clusters of 5–20 microgrids form, sharing generation and storage. Each cluster still has AC grid connection as backup.

**Stage 3 — Regional mesh** (Years 5–15): Converter nodes link clusters into regional meshes. Software-defined routing comes online. AC grid connection becomes backup rather than primary.

**Stage 4 — Full mesh** (Years 10–20+): Regional meshes interconnect. AC grid infrastructure is progressively retired or converted to HVDC backbone where cost-effective. Some AC infrastructure may persist indefinitely in areas where conversion is uneconomical — this is fine, the architecture accommodates it.

### Backward Compatibility

- Every DC microgrid includes AC outlets for legacy devices (via local DC-AC inverters), just as modern data centers provide both AC and DC power to racks
- Existing AC-powered devices work without modification (they plug into an inverter outlet instead of a grid outlet)
- The cost premium of including AC compatibility in a DC microgrid is small (~5% of distribution system cost) and declines as more devices ship with DC input
- The CIP includes a legacy device profile for AC devices connected through inverters, allowing them to participate in the market (their inverter acts as their agent)

---

## Why This Doesn't Exist Yet

The technology exists. The blockers are institutional:

1. **Regulatory capture**: Utilities earn guaranteed returns on capital assets under rate-of-return regulation. More infrastructure = more profit. Efficiency and decentralization are structurally disincentivized. This is not corruption — it's a rational response to the regulatory incentive structure.

2. **Interconnection barriers**: Rules designed to protect the one-way model make connecting distributed generation expensive and slow. The FERC interconnection queue had over 2,600 GW of capacity waiting as of 2024 — more than twice the total installed US generation capacity. Average wait time: 5 years. This is not a backlog — it's a bottleneck designed into the system.

3. **Standards fragmentation**: No universal protocol for energy device interoperability. IEEE 2030, IEC 61850, OpenADR, IEEE 2030.5 (SEP 2.0), SunSpec Modbus, and dozens of proprietary protocols all cover overlapping territory with incompatible implementations. The CIP is designed to unify these.

4. **Capital inertia**: ~$2.3 trillion in US electric utility assets (Edison Electric Institute, 2023). These assets are embedded in rate bases, amortization schedules, bond covenants, and pension fund portfolios. Even when replacement is economically rational, the financial entanglements resist change.

5. **Jurisdictional complexity**: Power regulation spans federal (FERC), state (50 PUCs), and local (thousands of municipalities) levels, each with different incentive structures and political dynamics. The Legal Framework addresses this with carefully scoped federal preemption.

These are not technical problems. They are legal, regulatory, and economic problems. Solving them requires a new legal framework purpose-built for this architecture.

See: [Legal Framework](../legal/framework.md) | [Implementation Playbook](../implementation/playbook.md)
