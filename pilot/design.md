# Pilot Project Design

## Purpose

50 operational proof-of-concept microgrids within 2 years. This document defines what they look like, where they go, what they measure, and what success looks like.

These pilots are not demonstrations — they are **production systems** that provide real power to real people. The goal is operational proof under real conditions, not lab results.

---

## 1. Site Selection

### 1.1 Required Diversity

The 50 pilots must cover the following dimensions:

| Dimension | Minimum Representation | Rationale |
|-----------|----------------------|-----------|
| **Climate** | 5+ ASHRAE climate zones | Prove performance in heat, cold, humid, arid, mixed |
| **Grid context** | Reliable grid, unreliable grid, no grid | Prove value across the reliability spectrum |
| **Scale** | Tier 1 (10+), Tier 2 (25+), Tier 3 (5+) | Cover all certification tiers |
| **Ownership** | Municipal (10+), military (5+), tribal (5+), university (5+), private (10+), cooperative (5+) | Prove across institutional contexts |
| **Geography** | Urban (10+), suburban (15+), rural (10+), island/remote (5+) | Different infrastructure baselines |
| **Disaster risk** | Hurricane zone (5+), wildfire zone (5+), winter storm zone (5+), heat dome zone (5+), earthquake zone (3+) | Must be online for the first disaster |

### 1.2 Priority Sites

These sites combine high impact, existing authority, and political value:

#### Military Installations (5 sites)

| Site | Tier | Rationale |
|------|------|-----------|
| Marine Corps Base Camp Pendleton, CA | 3 | Fire/PSPS risk, large base, existing solar |
| Fort Liberty (Bragg), NC | 3 | Hurricane risk, critical force projection hub |
| Joint Base Pearl Harbor-Hickam, HI | 3 | Island grid, highest electricity costs, national security showcase |
| Fort Wainwright, AK | 2 | Extreme cold, isolated grid, resilience imperative |
| Naval Station Norfolk, VA | 3 | Sea level rise, hurricane risk, largest naval base |

**Authority**: 10 U.S.C. § 2911 (DOD energy resilience mandate). No legislation required.
**Funding**: DOD ERCIP + DOE GRIP partnership.

#### Tribal Nations (5 sites)

| Site | Tier | Rationale |
|------|------|-----------|
| Navajo Nation, AZ/NM/UT | 2 | 10,000+ homes without grid power. Moral imperative. |
| Pine Ridge Reservation, SD | 2 | Extreme cold, unreliable grid, severe poverty |
| Blue Lake Rancheria, CA (expansion) | 2 | Existing microgrid — expand and upgrade to DC mesh |
| Quinault Indian Nation, WA | 2 | Tsunami and storm risk, isolated coastal community |
| Standing Rock Reservation, ND/SD | 2 | Extreme cold, unreliable grid, high political visibility |

**Authority**: Tribal sovereignty. No federal or state legislation required.
**Funding**: DOE Tribal Energy Program + USDA Rural Utilities Service + Microgrid Deployment Fund (when available).

#### University Campuses (5 sites)

| Site | Tier | Rationale |
|------|------|-----------|
| UC San Diego | 3 | Already operates a 42MW microgrid — upgrade to DC mesh with market |
| MIT | 2 | CHP + solar, dense urban campus, research capacity |
| University of Texas at Austin | 3 | Largest campus energy system in the US, Winter Storm Uri survivor |
| Georgia Tech | 2 | Southeast climate, strong power systems research program |
| University of Alaska Fairbanks | 2 | Extreme cold, isolated grid, campus CHP |

**Authority**: University governing boards. No legislation required.
**Funding**: DOE Office of Science + GRIP + university capital budgets.

#### Municipal Utilities (10 sites)

| Site | Tier | Rationale |
|------|------|-----------|
| Austin Energy, TX | 3 | Municipal utility, progressive energy policy, Winter Storm Uri |
| Sacramento Municipal Utility District (SMUD), CA | 3 | Leading municipal utility, existing DR programs |
| Los Angeles DWP, CA | 3 | Largest municipal utility, extreme heat risk |
| Orlando Utilities Commission, FL | 2 | Hurricane risk |
| Colorado Springs Utilities, CO | 2 | Military community, diverse climate |
| Gainesville Regional Utilities, FL | 2 | University town, hurricane risk |
| Traverse City Light & Power, MI | 2 | Small-city model, winter resilience |
| Santee Cooper, SC | 2 | Hurricane risk, rural service area |
| Eugene Water & Electric Board, OR | 2 | Pacific NW climate, progressive policy |
| CPS Energy, San Antonio, TX | 3 | Large municipal, extreme heat, Winter Storm Uri |

**Authority**: Municipal utility governing boards. No legislation required.
**Funding**: Municipal bonds + DOE GRIP + existing utility capital budgets.

#### Rural Electric Cooperatives (5 sites)

| Site | Tier | Rationale |
|------|------|-----------|
| Kit Carson Electric Cooperative, NM | 2 | Already fiber-connected, progressive management |
| Roanoke Electric Cooperative, NC | 2 | Rural southeast, hurricane and ice storm risk |
| Delta-Montrose Electric Association, CO | 2 | Mountain West, distributed territory |
| Chugach Electric Association, AK | 2 | Alaska resilience, isolated grid |
| Pedernales Electric Cooperative, TX | 2 | Largest co-op in TX, Winter Storm Uri, LBJ country (political narrative) |

**Authority**: Cooperative board vote. No legislation required.
**Funding**: USDA REAP + RUS loans + DOE GRIP + co-op member capital credits.

#### Private / Commercial (10 sites)

| Site | Tier | Rationale |
|------|------|-----------|
| Google data center campus (TBD) | 3 | Ultra-reliability requirement, massive load, corporate influence |
| A major hospital system (TBD) | 2 | Life-safety load, existing backup generation to integrate |
| A logistics/warehouse campus (TBD) | 2 | Large roof area (solar), consistent load profile |
| A mixed-use real estate development (TBD, new construction) | 2 | Greenfield DC-native showcase |
| A manufactured housing community (TBD) | 2 | Affordable housing demographic, high political value |
| 5 residential neighborhoods (TBD, via CCA or neighborhood association) | 1 | Consumer-facing proof, political story |

**Authority**: Property rights. No legislation required beyond existing interconnection rules.
**Funding**: Private capital + ITC + PACE financing.

#### Island / Remote (5 sites)

| Site | Tier | Rationale |
|------|------|-----------|
| Kodiak Island, AK | 2 | Already 99.7% renewable, add DC mesh and market |
| Vieques, Puerto Rico | 2 | Post-Maria devastation, underserved, political imperative |
| Molokai, HI | 2 | Island grid, high costs, community scale |
| American Samoa | 2 | US territory, extreme vulnerability, diesel-dependent |
| US Virgin Islands (St. Croix) | 2 | Post-hurricane rebuilding, federal territory |

**Authority**: Territorial/local government authority.
**Funding**: FEMA hazard mitigation grants + DOE island energy programs + GRIP.

---

## 2. Standard Technical Configuration

### 2.1 Common Architecture (All Pilots)

Every pilot, regardless of tier or context, must implement:

1. **DC distribution bus** (380V for commercial/community, 48V for residential)
2. **CIP-compliant devices** (or CIP adapters for legacy equipment)
3. **Local energy market** (clearing every 5 minutes minimum)
4. **Islanding capability** (can disconnect from external grid and self-sustain)
5. **Battery storage** (minimum per tier requirements in Legal Framework)
6. **Grid-forming inverter** (black start capable)
7. **Bidirectional AC-DC converter at PCC** (grid connection point)
8. **Telemetry and data collection** (all CIP messages logged for analysis)
9. **Consumer interface** (simple dashboard showing generation, consumption, cost, savings)
10. **Cybersecurity baseline** (TLS, device certificates, access control)

### 2.2 Tier-Specific Requirements

| Requirement | Tier 1 | Tier 2 | Tier 3 |
|-------------|--------|--------|--------|
| Generation capacity | ≥100% avg load | ≥100% avg load | ≥100% avg load |
| Storage duration | 4h at avg load | 8h at avg load | 24h at avg load |
| Islanding test | Monthly | Weekly | Continuous readiness |
| Market clearing | 5-minute intervals | 5-minute intervals | 1-minute intervals |
| Converter nodes | 0 (single building) | 2+ | 5+ |
| Data collection | Basic telemetry | Full CIP logging | Full CIP logging + market analytics |
| Cybersecurity | CIP-Lite security | Full CIP security | Full CIP security + penetration testing |

---

## 3. Data Collection and Metrics

### 3.1 Operational Metrics (Collected Continuously)

| Metric | Unit | Collection Interval | Purpose |
|--------|------|-------------------|---------|
| Power generation (by source) | kW | 1 second | Generation profile |
| Power consumption (by load) | kW | 1 second | Load profile |
| Battery state of charge | % | 1 second | Storage behavior |
| DC bus voltage | V | 100 ms | Power quality |
| DC bus voltage ripple | % p-p | 100 ms | Power quality |
| Fault events | count, type, duration | Per event | Reliability |
| Islanding events | count, duration, cause | Per event | Resilience |
| Market clearing prices | $/kWh | Per clearing cycle | Market behavior |
| Energy imports/exports | kWh | Per clearing cycle | Self-sufficiency |
| Device availability | % uptime | Hourly | Reliability |
| Communication latency | ms | Per message | CIP performance |
| CIP message volume | messages/sec | 1 minute | Protocol scaling |
| Consumer savings | $/month | Monthly | Economic case |

### 3.2 Success Metrics (Assessed Quarterly)

| Metric | Target | Threshold for "Success" |
|--------|--------|------------------------|
| **Uptime** | 99.99% (8.6 min/year downtime) | >99.9% (8.7 hr/year) |
| **Self-sufficiency ratio** | >90% of energy from local generation | >75% |
| **Islanding success rate** | 100% of planned islands successful | >95% |
| **Average consumer savings** | >30% reduction in energy cost | >15% |
| **Market clearing efficiency** | <3 seconds from bid close to clearing | <10 seconds |
| **Fault containment** | 100% of faults contained within microgrid | >95% |
| **DC power quality** | Voltage within ±5% of nominal, >99.9% of time | ±5%, >99% |
| **Participant satisfaction** | >80% satisfied or very satisfied | >60% |
| **CIP interoperability** | Devices from 3+ manufacturers interoperate | 2+ manufacturers |
| **Black start success** | 100% from cold start within 5 minutes | Within 15 minutes |

### 3.3 Disaster Resilience Test

The most important metric is what happens during an actual grid outage:

- **Every pilot must log performance during every external grid outage**, whether planned or unplanned
- Metrics during outage: time to island, loads maintained, loads shed, storage depletion rate, duration sustained, consumer experience
- **Annual planned islanding exercise**: Disconnect from external grid for 72 hours. Document everything.
- Results published publicly within 30 days of any outage event.

---

## 4. Reporting Framework

### 4.1 Quarterly Reports

Each pilot site publishes a quarterly report including:
- Operational metrics summary
- Success metrics scorecard (green/yellow/red)
- Notable events (faults, outages, market anomalies)
- Consumer feedback summary
- Lessons learned
- Cost data (actual vs. projected)

### 4.2 Annual Synthesis Report

DOE publishes an annual synthesis across all 50 pilots:
- Aggregate performance data
- Cross-site comparisons
- Technology readiness assessment
- Standards recommendations (feed into CIP updates)
- Policy recommendations (feed into legislative refinement)
- Updated financial model with actual data

### 4.3 Public Data Repository

All pilot data (anonymized for individual consumers) is published in real-time to a **public data repository**:
- Hosted by DOE / NREL
- API access for researchers, developers, and market analysts
- Standardized data format (CIP-native)
- Used by: academic researchers, insurance industry actuaries, CBO analysts, state energy offices evaluating adoption

---

## 5. Budget

### 5.1 Per-Site Average Costs

| Cost Category | Tier 1 (per site) | Tier 2 (per site) | Tier 3 (per site) |
|--------------|-------------------|-------------------|-------------------|
| Equipment and installation | $43K | $9.1M | $124M |
| Data collection infrastructure | $5K | $150K | $500K |
| Engineering and commissioning | $5K | $500K | $5M |
| First-year operations | $2K | $200K | $2M |
| **Total per site** | **$55K** | **$9.95M** | **$131.5M** |

### 5.2 Total Program Budget

| Category | Count | Total Cost |
|----------|-------|-----------|
| Tier 1 pilots | 15 | $825K |
| Tier 2 pilots | 30 | $298.5M |
| Tier 3 pilots | 5 | $657.5M |
| Program management and coordination | — | $20M |
| Data infrastructure and reporting | — | $10M |
| Standards testing and certification (pilot devices) | — | $5M |
| Workforce training (pilot site crews) | — | $15M |
| Communications and public engagement | — | $5M |
| Contingency (15%) | — | $151M |
| **Total program** | **50 sites** | **$1.16B** |

**Funding sources**:
- DOE GRIP: $500M (from existing $10.5B appropriation)
- DOD ERCIP: $100M (military sites)
- DOE Tribal Energy Program: $50M
- USDA REAP/RUS: $50M
- Municipal bonds and utility capital: $300M
- Private investment: $100M
- FEMA hazard mitigation: $60M

This is approximately 0.1% of the $1.16T in annual grid costs (maintenance + failures). It is a rounding error on the problem it solves.

---

## 6. Timeline

| Month | Milestone |
|-------|-----------|
| 0–3 | Site selection finalized. MOUs signed with all 50 sites. |
| 3–6 | Engineering design completed for all Tier 2 and 3 sites. Equipment procurement begins. |
| 6–9 | Tier 1 pilots operational (15 sites). Construction begins on Tier 2 sites. |
| 9–12 | First 10 Tier 2 pilots operational. Data collection and reporting framework live. |
| 12–18 | All Tier 2 pilots operational. Tier 3 construction underway. First quarterly synthesis published. |
| 18–24 | All 50 pilots operational. First annual planned islanding exercises completed. |
| 24–30 | First full annual synthesis report published. Standards recommendations issued. |
| 24+ | Ongoing operation, data collection, and reporting. Pilots become permanent infrastructure. |

---

## 7. Risk Management

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Equipment supply chain delays | Medium | Medium | Order long-lead items (transformers, battery modules) in month 1. Dual-source critical components. |
| Utility obstruction at interconnection | High | Medium | Military, tribal, and municipal utility sites bypass utility control. Private sites use federal ombudsman if needed. |
| Technical failure at a high-visibility site | Medium | High | Redundancy in design. Rapid-response engineering team. Transparent public reporting (honesty about failures builds more credibility than hiding them). |
| Cybersecurity incident | Low | Very High | Full CIP security stack from day one. Penetration testing before commissioning. Incident response plan per site. Federal cyber support from CISA. |
| Consumer dissatisfaction | Low | High | Simple, default-safe consumer interface. 24/7 support line. Backstop rate guarantees no consumer is worse off. |
| Natural disaster during construction | Medium | Medium | Prioritize disaster-prone sites for early completion. Ruggedized construction standards. |
| Political opposition (state or local) | Medium | Medium | Site selection favors jurisdictions with existing authority (military, tribal, municipal). Private property sites don't need political approval. |

---

*These 50 pilots are not experiments. They are the first 50 nodes of the new grid. Every design decision, every data point, every success and failure feeds directly into the standards process, the legislative effort, and the financial model. They are the proof that makes everything else possible.*

See: [System Architecture](../concept/architecture.md) | [Legal Framework](../legal/framework.md) | [Implementation Playbook](../implementation/playbook.md)
