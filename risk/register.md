# Risk Register

## Systematic Threat Analysis

Every risk has a likelihood, an impact, and a mitigation. This register covers technical, political, market, legal, cybersecurity, and social risks. Each is assessed on a 5-point scale.

**Likelihood**: 1 (Rare) — 2 (Unlikely) — 3 (Possible) — 4 (Likely) — 5 (Almost Certain)
**Impact**: 1 (Negligible) — 2 (Minor) — 3 (Moderate) — 4 (Major) — 5 (Catastrophic)
**Risk Score**: Likelihood × Impact (1–25)

---

## 1. Technical Risks

| ID | Risk | Likelihood | Impact | Score | Mitigation | Residual Risk |
|----|------|-----------|--------|-------|------------|---------------|
| T-1 | DC solid-state breaker costs don't decline as projected, making DC distribution uneconomic vs. AC | 3 | 4 | 12 | Hybrid AC/DC approach during transition. AC distribution within microgrids remains an option — the mesh architecture works with either. Fund accelerated R&D through DOE. | Medium |
| T-2 | CIP standard is too complex for constrained devices, limiting adoption | 2 | 3 | 6 | CIP-Lite profile designed for <32KB RAM. Gateway architecture handles translation. Reference implementation provides free starting point. | Low |
| T-3 | Battery supply chain constraints (lithium, cobalt) limit storage deployment | 3 | 3 | 9 | Technology diversification: LFP (no cobalt), sodium-ion, iron-air, flow batteries. No single chemistry is load-bearing. Domestic manufacturing incentives. | Medium |
| T-4 | Grid-forming inverter technology fails at large scale (untested at 50MW+ mesh level) | 2 | 4 | 8 | Pilot projects test at increasing scale. Tier 3 pilots at 50MW. IEEE 2800 standard provides design basis. Fallback: retain synchronous condensers at backbone nodes during transition. | Low-Medium |
| T-5 | DC arc flash incidents cause injuries, generating safety backlash | 3 | 4 | 12 | Mandatory AFCIs on all DC circuits. Solid-state breakers limit arc energy. Lower residential voltage (48V) below arc-sustaining threshold. Rigorous training program. Insurance requirement ensures financial accountability. | Medium |
| T-6 | Communication network for market clearing is unreliable, causing market failures | 2 | 3 | 6 | Fail-safe design: communication loss → local autonomous operation. Power delivery never depends on communication. Markets resume when communication is restored. Dedicated communication infrastructure for critical paths. | Low |
| T-7 | Black start failure at a Tier 3 microgrid during an actual emergency | 2 | 5 | 10 | Mandatory annual black start testing (certification requirement). Battery-based grid forming is well-understood. Redundant grid-forming inverters at Tier 3. Backup diesel for initial energization if needed. | Low-Medium |
| T-8 | Interoperability failures between CIP devices from different manufacturers | 3 | 3 | 9 | Open-source reference implementation. Mandatory compliance testing at EPSB labs. Certification required before market. Annual interoperability "plugfest" events (modeled on USB-IF). | Medium |

---

## 2. Political and Regulatory Risks

| ID | Risk | Likelihood | Impact | Score | Mitigation | Residual Risk |
|----|------|-----------|--------|-------|------------|---------------|
| P-1 | Federal legislation fails to pass (utility lobbying, partisan gridlock) | 4 | 4 | 16 | State-first strategy: 5+ states adopt model act independently. Phase 0 actions proceed under existing law. Military and tribal deployments don't require legislation. Economic momentum makes federal action inevitable even if delayed. | High |
| P-2 | Federal legislation passes but is watered down (key provisions stripped) | 4 | 3 | 12 | Non-severability clause on core provisions (Right to Generate, Right to Interconnect). Coalition fights for clean bill. If watered down, state-level action fills gaps. | Medium-High |
| P-3 | State PUCs obstruct implementation even after state law passes | 4 | 3 | 12 | Federal interconnection ombudsman overrides local obstruction. Governor appoints reform commissioners. Intervenor funding enables consumer advocates to challenge PUC inaction. Private right of action allows court enforcement. | Medium |
| P-4 | Change in administration reverses federal policy | 3 | 4 | 12 | Bipartisan framing from day one. Embed policy in multiple agencies (DOD, DOE, FERC, NIST) so no single executive action can reverse it. Tax credits have bipartisan support history. Once pilots and microgrids are built, they create a constituency that defends them. | Medium |
| P-5 | Utility-funded astroturf campaign turns public opinion | 3 | 3 | 9 | Proactive communications strategy (toolkit). Real stories from pilot communities. Transparent funding disclosure requirements. Counter-narrative: "Who's paying for that ad?" | Medium |
| P-6 | Interstate compact coordination fails (states can't agree on terms) | 3 | 2 | 6 | Federal standards set the floor. Interstate compacts are helpful but not required — microgrids in different states interconnect through FERC-regulated converter nodes regardless. | Low |

---

## 3. Market and Economic Risks

| ID | Risk | Likelihood | Impact | Score | Mitigation | Residual Risk |
|----|------|-----------|--------|-------|------------|---------------|
| M-1 | Local energy markets are manipulated by sophisticated actors | 3 | 4 | 12 | Anti-manipulation provisions (FERC authority, penalties, whistleblower protections). Market monitoring by Regional Mesh Coordinators. Small market size limits manipulation profit. Residential price caps prevent consumer harm even if manipulation occurs. | Medium |
| M-2 | Market volatility causes consumer backlash (high price spikes) | 3 | 4 | 12 | Backstop rate cap for all residential customers. Default service available to anyone who doesn't want to participate. Price ceilings and floors configurable by each consumer. The market is opt-in, not mandatory. | Medium |
| M-3 | Private investment doesn't materialize at needed scale | 2 | 4 | 8 | Tax credits (30–55%) de-risk investment. PACE financing, green mortgages, municipal bonds provide capital access. Pilot project data demonstrates returns. $2.5T market opportunity attracts capital by its scale alone. | Low-Medium |
| M-4 | Stranded asset costs are higher than projected, straining transition financing | 3 | 3 | 9 | Independent audit required before recovery begins. 15-year recovery cap limits exposure. Return OF, not ON — no profit on transition. Ratepayer advocate can challenge. Fossil plants after 2025 excluded. | Medium |
| M-5 | Insurance industry refuses to underwrite microgrid liability | 2 | 3 | 6 | Framework mandates coverage (insurers may not exclude). Federal reinsurance backstop (TRIA model). Pilot data demonstrates safety record. Insurance industry has economic incentive (reduced grid failure claims). | Low |
| M-6 | Utility death spiral in early transition (customers leave faster than stranded assets can be recovered) | 3 | 4 | 12 | Transition Charge is non-bypassable — all energy transactions in the former territory pay it. Declining balance ensures the charge decreases over time. 15-year cap limits the exposure. Even if all customers leave the utility, the charge persists on all transactions in the territory. | Medium |

---

## 4. Legal and Constitutional Risks

| ID | Risk | Likelihood | Impact | Score | Mitigation | Residual Risk |
|----|------|-----------|--------|-------|------------|---------------|
| L-1 | Federal preemption provisions challenged under Tenth Amendment | 3 | 4 | 12 | Preemption narrowly tailored to interstate commerce and technical standards. Precedent: Telecommunications Act survived similar challenges. Commerce Clause authority for interstate energy markets is well-established. | Medium |
| L-2 | Utility restructuring challenged as unconstitutional taking | 3 | 4 | 12 | Functional separation is regulation, not confiscation. Utilities retain asset ownership. Stranded asset recovery ensures "reasonable return." 15-year transition period. Precedent: telecom and airline deregulation survived Takings challenges. | Medium |
| L-3 | FERC's expanded jurisdiction challenged as exceeding statutory authority | 2 | 3 | 6 | New legislation explicitly grants expanded authority (this isn't an agency reinterpretation, it's a new Congressional mandate). Clear legislative intent and definitions limit non-delegation concerns. | Low |
| L-4 | CIP mandate challenged as compelled commercial speech or product regulation | 1 | 2 | 2 | Technical standards for products in interstate commerce are well-within Congressional authority. Precedent: FCC equipment authorization, EPA emissions standards, FDA drug approval. Rational basis review applies. | Very Low |
| L-5 | Emergency powers provisions challenged as executive overreach | 2 | 3 | 6 | 30-day auto-expiry limits scope. Post-hoc judicial review ensures accountability. Compensation requirement for affected parties. Modeled on existing FERC emergency authority (already upheld). | Low |

---

## 5. Cybersecurity Risks

| ID | Risk | Likelihood | Impact | Score | Mitigation | Residual Risk |
|----|------|-----------|--------|-------|------------|---------------|
| C-1 | State-sponsored attack on the energy mesh | 3 | 5 | 15 | Mesh architecture limits blast radius (compromise one microgrid, others unaffected). Islanding as default response to intrusion. No single point of failure. NIST security standards mandatory. CISA coordination. Supply chain security requirements for critical components. | Medium-High |
| C-2 | Mass compromise of IoT/CIP devices (botnet) | 3 | 4 | 12 | Mandatory device certificates (no default passwords). Automatic security updates for Standard-tier devices. Revocation via OCSP. Segmented network (devices can't directly communicate across microgrids without going through converter node authentication). | Medium |
| C-3 | Market manipulation via hacked devices (fake bids, false telemetry) | 2 | 3 | 6 | COSE message signatures provide non-repudiation. Anomaly detection at market operator level. Settlement reconciliation catches discrepancies. Revenue-grade metering at converter nodes provides ground truth independent of device telemetry. | Low |
| C-4 | Ransomware attack on microgrid controllers | 3 | 3 | 9 | Microgrid controllers fail safe to local autonomous operation. Backup controller images stored offline. Tier 2/3 require quarterly vulnerability scanning. Tier 3 requires annual penetration testing. Insurance covers business interruption. | Medium |
| C-5 | Compromise of EPSB root CA (catastrophic identity failure) | 1 | 5 | 5 | Hardware Security Module (HSM) for root CA. Offline root (only used to sign intermediate CAs). Multi-party key ceremony. Annual audit. Emergency certificate revocation and re-issuance procedures. | Low |
| C-6 | Privacy breach of consumer energy data | 3 | 3 | 9 | Consumer ownership of data. Opt-in consent for sharing. Encryption in transit and at rest. 3-year retention limit. Breach notification + $100/consumer penalty. Warrant requirement for law enforcement access. | Medium |

---

## 6. Social and Adoption Risks

| ID | Risk | Likelihood | Impact | Score | Mitigation | Residual Risk |
|----|------|-----------|--------|-------|------------|---------------|
| S-1 | Consumer confusion / complexity aversion slows adoption | 3 | 3 | 9 | Set-and-forget design. Simple consumer interface (monthly budget + comfort preferences). Default service always available as fallback. Denmark's lesson: automate everything, don't show real-time prices. | Medium |
| S-2 | Equity gap: wealthy neighborhoods get microgrids, poor neighborhoods don't | 3 | 4 | 12 | Enhanced tax credits for LMI communities (40%) and EJ communities (55%). Free community microgrid participation for low-income households. Backstop rate with 25% LMI discount. Universal service obligation. Priority deployment funding for underserved areas. | Medium |
| S-3 | Workforce transition provisions are insufficient; displaced workers organize opposition | 2 | 4 | 8 | Generous provisions: 80% bridge salary for 24 months, retraining, relocation assistance, priority hiring, pension guarantees. Early engagement with IBEW and other unions. Union representatives on advisory board. | Low-Medium |
| S-4 | NIMBYism blocks specific pilot or infrastructure sites | 3 | 2 | 6 | Most infrastructure is small-scale and unobtrusive (rooftop solar, indoor batteries, pad-mounted converter nodes). DC distribution in existing rights-of-way doesn't require new corridors. Community engagement from day one. Aesthetic design standards. | Low |
| S-5 | Public perception event: microgrid-related fire or injury | 2 | 4 | 8 | Rigorous safety standards (IEEE, UL, NEC). Mandatory insurance. Transparent incident reporting. Compare to baseline: the current grid causes thousands of fires per year (utility-caused wildfires alone killed 100+ people in California). Microgrids are demonstrably safer. | Low-Medium |

---

## 7. Top 10 Risks by Score

| Rank | ID | Risk | Score | Status |
|------|----|------|-------|--------|
| 1 | P-1 | Federal legislation fails to pass | 16 | Mitigated by state-first strategy |
| 2 | C-1 | State-sponsored cyberattack on energy mesh | 15 | Mitigated by architecture (no single point of failure) |
| 3 | T-1 | DC breaker costs don't decline | 12 | Mitigated by AC/DC hybrid option |
| 4 | T-5 | DC arc flash incidents | 12 | Mitigated by safety standards and low-voltage residential |
| 5 | P-2 | Legislation watered down | 12 | Mitigated by non-severability + state action |
| 6 | P-3 | PUC obstruction | 12 | Mitigated by federal ombudsman + private right of action |
| 7 | P-4 | Administration change reverses policy | 12 | Mitigated by bipartisan framing + multi-agency embedding |
| 8 | M-1 | Market manipulation | 12 | Mitigated by anti-manipulation provisions + price caps |
| 9 | M-2 | Market volatility backlash | 12 | Mitigated by backstop rate + opt-in design |
| 10 | M-6 | Utility death spiral | 12 | Mitigated by non-bypassable transition charge |

### Overall Risk Assessment

**The dominant risks are political, not technical.** The technology works. The economics work. The primary threat is that incumbent interests use political and regulatory power to delay or block implementation. The mitigation strategy (state-first, military/tribal/municipal pathways, coalition building, bipartisan framing) is designed specifically for this threat profile.

No single risk is fatal. The architecture is designed with redundancy at every level — technical, legal, political, and financial. If any single component fails, the others continue to function and create pressure for the failed component to catch up.

---

*This register should be reviewed and updated quarterly. New risks should be added as they emerge. Risk scores should be adjusted based on actual events and changing conditions. The top 10 should be reviewed at every coalition leadership meeting.*

See: [Implementation Playbook](../implementation/playbook.md) | [Opposition Analysis](./opposition-analysis.md)
