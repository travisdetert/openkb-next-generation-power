# Legal Framework for Next-Generation Power Systems

## Purpose and Scope

This framework provides the legal architecture necessary to enable a transition from the current centralized, utility-monopoly power grid to a decentralized, market-based, mesh-topology power system as described in the [System Architecture](../concept/architecture.md). It addresses federal, state, and local regulatory structures and proposes new legislation, regulatory reform, and institutional design.

The goal is not to destroy existing utilities but to **open the architecture** — the same way the Telecommunications Act of 1996 did not destroy AT&T but forced open access that enabled the internet economy.

This document is structured as draft legislation with commentary. Each Part corresponds to a standalone bill or title within an omnibus energy act. Section numbering follows federal legislative drafting conventions.

---

## Part 0: Definitions

### Sec. 001. Definitions.

As used in this Act, the following terms have the meanings given:

**(a) "Backstop Rate"** means the regulated per-kilowatt-hour rate established by FERC under Sec. 134(a), at which the provider of last resort must supply electricity to any residential customer who requests default service, and which serves as a ceiling on the effective price paid by any residential customer who does not affirmatively elect market-based service.

**(b) "Common Interoperability Protocol" or "CIP"** means the open, non-proprietary set of technical standards, data formats, communication protocols, and application programming interfaces developed and maintained by the Energy Protocol Standards Body under Sec. 123, governing the interoperation of all Grid-Connected Devices, including device discovery, capability advertisement, market bidding, dispatch commands, metering, settlement, and fault reporting.

**(c) "Converter Node"** means a bidirectional power conversion facility located at the electrical interconnection point between two or more Microgrids, or between a Microgrid and the Macro-Mesh, that (1) performs voltage conversion, frequency conversion, or both; (2) implements bidirectional metering and settlement; (3) supports software-defined routing commands from authorized coordinators; and (4) maintains fault isolation capability sufficient to interrupt faults within one millisecond. Converter Nodes are the functional equivalent of internet exchange points in the energy mesh topology described in the [System Architecture, Layer 2](../concept/architecture.md).

**(d) "Converter Node Operator"** means any person or entity that owns, operates, or controls a Converter Node and is certified by FERC under Sec. 122.

**(e) "Energy Protocol Standards Body" or "EPSB"** means the non-profit, multi-stakeholder standards organization established under Sec. 123(b) to develop and maintain the Common Interoperability Protocol.

**(f) "Energy Transaction"** means any sale, purchase, exchange, or transfer of electrical energy between two or more parties through the Macro-Mesh or within a Microgrid, whether settled through a Local Energy Market, bilateral contract, or default service arrangement.

**(g) "Generation Company"** means the entity resulting from the functional separation of an existing utility under Sec. 211, which owns or operates generation assets and competes in energy markets without special privileges or guaranteed rates of return.

**(h) "Grid-Connected Device"** means any device, system, or apparatus that is electrically interconnected to a Microgrid or the Macro-Mesh and that generates, stores, converts, controls, meters, or consumes electrical energy, including but not limited to solar panels, wind turbines, battery storage systems, inverters, electric vehicle chargers, smart appliances, microgrid controllers, and converter nodes.

**(i) "Infrastructure Company"** means the entity resulting from the functional separation of an existing utility under Sec. 211, which owns and maintains physical distribution assets, Converter Nodes, and backbone infrastructure, and is regulated as a common carrier.

**(j) "Local Energy Market"** means a real-time market for the purchase and sale of electrical energy operated within or among one or more Microgrids, in which market clearing occurs at intervals of no longer than five minutes, and which is subject to the consumer protection requirements of Sec. 134.

**(k) "Low-Income Household"** means a household whose annual income does not exceed 200 percent of the Federal Poverty Level as defined by the Department of Health and Human Services, consistent with the eligibility standard for the Low Income Home Energy Assistance Program (LIHEAP) under 42 U.S.C. Sec. 8624(b)(2).

**(l) "Macro-Mesh"** means the interconnected network of Microgrids and Converter Nodes that collectively form the federated, mesh-topology power system described in the [System Architecture, Layer 2](../concept/architecture.md), through which electrical energy flows bidirectionally among participating Microgrids.

**(m) "Market Company"** means the entity resulting from the functional separation of an existing utility under Sec. 211, which operates Local Energy Markets, metering systems, and settlement processes, and is regulated as an independent market operator.

**(n) "Microgrid"** means a bounded electrical system with defined interconnection points, capable of operating independently from the Macro-Mesh (islanding), that contains within its boundaries (1) one or more sources of electrical generation, (2) energy storage, and (3) electrical load. A Microgrid is classified by tier as follows:
- **(1) Tier 1 (Residential Microgrid)**: a Microgrid serving a single building or small cluster of buildings, with aggregate generation capacity of less than 100 kilowatts.
- **(2) Tier 2 (Community Microgrid)**: a Microgrid serving a neighborhood, campus, or similar area, with aggregate generation capacity of 100 kilowatts or more but less than 10 megawatts.
- **(3) Tier 3 (District Microgrid)**: a Microgrid serving a large campus, industrial facility, municipal district, or similar area, with aggregate generation capacity of 10 megawatts or more. Any Microgrid containing a nuclear generation source, regardless of capacity, is classified as Tier 3.

**(o) "Microgrid Operator"** means any person or entity that owns, operates, or controls a Microgrid and is certified under Sec. 121.

**(p) "Prudently Incurred Costs"** means capital expenditures or long-term contractual commitments that satisfy all of the following criteria: (1) the investment was reasonable at the time it was made, based on the information available to the investing entity; (2) the investment was consistent with prevailing industry practice at the time it was made; (3) the investment was approved by the relevant state Public Utility Commission or other regulatory body with jurisdiction at the time of approval; and (4) the investment was not the subject of fraud, self-dealing, or material misrepresentation to the approving regulatory body. An investment in a fossil-fuel-fired generation facility whose construction commenced after January 1, 2025, is rebuttably presumed not to be a Prudently Incurred Cost.

**(q) "Punitive Fee"** means any fee, surcharge, charge, or rate component imposed on a person or entity engaged in distributed generation or energy storage that exceeds the documented, auditable cost of interconnection and grid services directly attributable to that person's or entity's interconnection and use of the grid. The documented cost must be supported by a cost-of-service study filed with and approved by the relevant regulatory authority.

**(r) "Qualified Participant"** means any person, entity, cooperative, municipality, tribal nation, or other organization that (1) meets the applicable certification requirements for its Microgrid tier under Sec. 121, and (2) has interconnection rights under Sec. 113.

**(s) "Region"** means the service territory of the relevant Regional Mesh Coordinator as defined under Sec. 712, which shall correspond to the geographic boundaries of the predecessor ISO or RTO, as adjusted by FERC to account for the evolving mesh topology.

**(t) "Regional Mesh Coordinator"** means a successor entity to an existing Independent System Operator (ISO) or Regional Transmission Organization (RTO), certified by FERC under Sec. 712, that provides inter-Microgrid market transparency, reliability coordination, and cybersecurity coordination within a Region.

**(u) "Unreasonable Restriction"** means any requirement imposed on the installation, operation, or interconnection of a generation or storage system that meets any one of the following criteria: (1) the requirement is not based on documented safety or reliability concerns supported by engineering analysis; (2) the requirement imposes costs on the applicant exceeding 10 percent of the total installation cost of the generation or storage system; or (3) the requirement creates delays exceeding 90 calendar days from the date of a complete application. The burden of demonstrating that a restriction is reasonable rests on the entity imposing the restriction.

---

## Part I: Constitutional and Federal Foundation

### Title 1 — The Energy Commons Act

#### Sec. 111. Declaration of Energy as Critical Infrastructure Commons.

(a) Electrical energy distribution infrastructure is declared a commons — comparable to roads, navigable airwaves, and the internet backbone. This declaration establishes the following obligations:

(1) **Open Access.** No entity may deny interconnection to a Qualified Participant.

(2) **Non-Discriminatory Routing.** Electrical energy from any source must be transported through the Macro-Mesh on equal terms, without preference based on the identity of the generator, the technology employed, or the ownership structure of the source.

(3) **Common Protocol Mandate.** All Grid-Connected Devices sold, installed, or interconnected within the United States after 3 years after the date of enactment of this Act must implement the Common Interoperability Protocol as specified in Sec. 123.

(b) **Legal Basis.** The authority for this declaration rests on the Commerce Clause of the United States Constitution (Art. I, Sec. 8, cl. 3), consistent with the legal basis for the Federal Communications Act of 1934, the Telecommunications Act of 1996, and the Federal Power Act of 1935.

(c) **Effective Date.** This section takes effect on the date of enactment of this Act.

#### Sec. 112. Right to Generate.

(a) Every property owner and lessee has the legal right to generate electricity on or at the property and to sell surplus electrical energy to any willing buyer, subject only to safety certification requirements established under this Act.

(b) This right:

(1) **Preempts** state and local laws, ordinances, and regulations that prohibit or constitute an Unreasonable Restriction on distributed generation;

(2) **Preempts** utility tariffs that impose Punitive Fees on distributed generation;

(3) **Cannot be waived** by homeowners' association covenants, lease agreements, deed restrictions, or any other private contractual provision. Any such provision purporting to waive this right is void and unenforceable; and

(4) Is modeled on the Solar Rights Acts enacted in California (Cal. Civ. Code Sec. 714), Colorado (C.R.S. 38-30-168), and similar states, but is extended to all generation types and made federal.

(c) **Effective Date.** This section takes effect 180 days after the date of enactment of this Act.

#### Sec. 113. Right to Interconnect.

(a) Any generation or storage device that meets published safety and interoperability standards established under this Act has the right to interconnect to the applicable local Microgrid or the Macro-Mesh within 90 calendar days of the submission of a complete application.

(b) **Burden of Proof.** The burden rests on the grid operator or Microgrid Operator to demonstrate cause for denial of interconnection. The applicant is not required to demonstrate that interconnection will not cause harm; rather, the operator must demonstrate, by clear and convincing evidence, that interconnection would create a specific, documented safety or reliability risk that cannot be mitigated by reasonable modifications.

(c) **Deemed Approved.** If the grid operator or Microgrid Operator fails to issue a written decision on a complete interconnection application within 90 calendar days, the application is deemed approved, and the applicant may proceed with interconnection.

(d) **Federal Interconnection Ombudsman.** There is established within FERC the Office of the Federal Interconnection Ombudsman, which shall have the authority to:

(1) Receive and investigate complaints regarding interconnection delays or denials;

(2) Issue binding orders requiring interconnection; and

(3) Impose administrative penalties of up to $10,000 per day (adjusted annually by CPI-U pursuant to Sec. 901) on any entity that unreasonably delays or denies interconnection.

(e) **Effective Date.** This section takes effect 1 year after the date of enactment of this Act.

#### Sec. 114. Restructuring of FERC Mandate.

(a) The mandate of the Federal Energy Regulatory Commission is amended as follows:

(1) **From**: Regulating interstate wholesale electricity markets and interstate transmission of electrical energy.

(2) **To**: Ensuring open access, fair markets, protocol compliance, and system reliability across the federated Macro-Mesh, in addition to retained existing authorities not inconsistent with this Act.

(b) **New FERC Responsibilities.** In addition to its existing authorities, FERC shall:

(1) Certify Microgrid Operators and Converter Node Operators;

(2) Enforce the Common Interoperability Protocol;

(3) Operate the federal interconnection dispute resolution process through the Office of the Federal Interconnection Ombudsman;

(4) Publish real-time market transparency data for all Local Energy Markets and inter-Microgrid markets;

(5) Prevent market manipulation in Local Energy Markets and inter-Microgrid markets;

(6) Administer the Universal Energy Service Fund established under Sec. 135; and

(7) Exercise emergency powers as provided in Sec. 801.

(c) **Effective Date.** This section takes effect 1 year after the date of enactment of this Act.

---

### Title 2 — Federal Microgrid and Mesh Standards Act

#### Sec. 121. Microgrid Certification.

(a) There is established a federal Microgrid certification process, administered by FERC in coordination with state Public Utility Commissions. Certification requirements are as follows:

(1) **Tier 1 — Residential Microgrid** (single building or small cluster, aggregate generation capacity less than 100 kW):
- (A) Self-certification with sign-off by a licensed electrician or professional engineer;
- (B) Compliance with UL 3141 (or successor standard) and IEEE 1547 (or successor standard) for interconnection and safety;
- (C) Implementation of the Common Interoperability Protocol;
- (D) No utility approval required.

(2) **Tier 2 — Community Microgrid** (neighborhood/campus, aggregate generation capacity of 100 kW to less than 10 MW):
- (A) Professional engineering certification by a licensed professional engineer;
- (B) Demonstrated islanding capability verified by commissioning test;
- (C) Minimum energy storage duration of 4 hours at average load;
- (D) Annual safety inspection by a certified inspector; and
- (E) Implementation of the Common Interoperability Protocol.

(3) **Tier 3 — District Microgrid** (large campus/industrial/municipal, aggregate generation capacity of 10 MW or more, or any Microgrid containing a nuclear generation source regardless of capacity):
- (A) Full engineering review and commissioning by a licensed professional engineer;
- (B) Demonstrated black start capability verified by commissioning test;
- (C) Minimum energy storage duration of 24 hours at average load;
- (D) Continuous monitoring and reporting to the relevant Regional Mesh Coordinator; and
- (E) Implementation of the Common Interoperability Protocol.

(b) **Effective Date.** This section takes effect 2 years after the date of enactment of this Act.

#### Sec. 122. Converter Node Standards.

(a) All Converter Nodes interconnected to the Macro-Mesh must:

(1) Meet published power quality standards (as established by EPSB and approved by FERC) for all electrical systems to which the node is interconnected;

(2) Implement bidirectional metering and settlement in accordance with the Common Interoperability Protocol;

(3) Support software-defined routing commands from authorized Regional Mesh Coordinators;

(4) Maintain fault isolation capability sufficient to interrupt faults within one millisecond;

(5) Be accessible to any certified Microgrid Operator on non-discriminatory terms and at rates that do not exceed documented cost of service plus a reasonable return as approved by FERC; and

(6) Maintain supercapacitor or equivalent energy storage for voltage smoothing and fault ride-through, as specified in the [System Architecture, Layer 3](../concept/architecture.md).

(b) **Effective Date.** This section takes effect 2 years after the date of enactment of this Act.

#### Sec. 123. Common Interoperability Protocol (CIP).

(a) **Mandate.** The Secretary of Energy, in coordination with FERC and NIST, shall cause to be developed and adopted a Common Interoperability Protocol for all Grid-Connected Devices.

(b) **Energy Protocol Standards Body (EPSB).** The CIP shall be developed and maintained by the Energy Protocol Standards Body, a non-profit organization established under this section with the following characteristics:

(1) **Governance.** The EPSB board shall include representatives of: device manufacturers, Microgrid Operators, Converter Node Operators, utilities (including successor Infrastructure Companies, Market Companies, and Generation Companies), consumer advocacy organizations, tribal nations, state regulators, and federal agencies. No single stakeholder category may hold more than 25 percent of board seats. A minimum of 3 seats shall be held by elected consumer representatives.

(2) **Process.** The CIP shall be developed through an open, multi-stakeholder consensus process modeled on the Internet Engineering Task Force (IETF) Request for Comments (RFC) process.

(3) **Scope.** The CIP must cover, at minimum: device discovery, capability advertisement, market bidding, dispatch commands, metering, settlement, fault reporting, cybersecurity authentication, and data privacy controls.

(4) **Openness.** All CIP specifications shall be published openly, free of charge, and free of proprietary licensing requirements. No patent, copyright, or trade secret may be asserted to restrict implementation of the CIP.

(5) **Funding.** The EPSB shall be funded by a per-device certification fee assessed on manufacturers of Grid-Connected Devices, in an amount determined by FERC to be sufficient to fund EPSB operations. The EPSB shall not be funded by Congressional appropriation.

(c) **Compliance Timeline.**

(1) All Grid-Connected Devices manufactured for sale or sold in the United States after 3 years after the date of enactment of this Act must implement the CIP.

(2) Backward compatibility adapters for legacy devices must be commercially available no later than 3 years after the date of enactment of this Act. The cost of adapters for devices installed before the compliance date shall be borne by the Infrastructure Company serving the relevant territory, recoverable as a Prudently Incurred Cost.

(d) **Effective Date.** The EPSB shall be established within 1 year after the date of enactment of this Act. The CIP development process shall commence immediately upon EPSB establishment.

---

### Title 3 — Federal Energy Market Reform Act

#### Sec. 131. Local Energy Markets.

(a) **Authorization.** Any certified Microgrid may operate a Local Energy Market for the purchase and sale of electrical energy among participants within the Microgrid.

(b) **Market Clearing.** Market clearing must occur at intervals of no longer than 5 minutes, with a design goal of sub-second clearing as technology permits.

(c) **Equal Access.** All Qualified Participants within a Local Energy Market must have equal and simultaneous access to price information, bid and offer data, and market clearing results.

(d) **Published Rules.** Market rules must be published, non-discriminatory, and filed with the relevant state Public Utility Commission and FERC.

(e) **Consumer Protection.** Residential participants in any Local Energy Market may set price ceilings and price floors on their individual transactions. No residential participant may be charged more than the Backstop Rate unless the participant has affirmatively elected market-based pricing and has set a price ceiling that exceeds the Backstop Rate.

(f) **Effective Date.** This section takes effect 3 years after the date of enactment of this Act.

#### Sec. 132. Inter-Microgrid Markets.

(a) Power trading between Microgrids occurs through Converter Nodes.

(b) Converter Node Operators may charge transmission fees that are cost-based and approved by FERC. Value-based pricing of transmission services is prohibited.

(c) **Anti-Monopoly.** No single entity, together with its affiliates, may own or control more than 30 percent of Converter Node capacity within any Region. For purposes of this subsection, "control" includes direct ownership, lease, management agreement, or any arrangement that provides effective operational control. See Sec. 851 for additional antitrust provisions.

(d) Regional Mesh Coordinators provide market transparency, reliability coordination, and dispute resolution, but do not dispatch generation or direct power flows except during declared emergencies under Sec. 801.

(e) **Effective Date.** This section takes effect 3 years after the date of enactment of this Act.

#### Sec. 133. Anti-Manipulation.

(a) FERC's existing anti-manipulation authority under Section 222 of the Federal Power Act (16 U.S.C. 824v) is extended to Local Energy Markets and inter-Microgrid markets.

(b) **Prohibited Conduct.** The following conduct is prohibited:

(1) Wash trading or any transaction that does not involve a genuine change in beneficial ownership;

(2) Artificial congestion created by withholding available Converter Node capacity or routing power through congested paths when uncongested alternatives exist;

(3) Withholding available generation capacity to manipulate market prices;

(4) Predatory pricing below marginal cost with the intent to eliminate competition; and

(5) Any other scheme or artifice to manipulate prices or market conditions.

(c) **Whistleblower Protections.** Any person who reports a violation of this section, or any other violation of this Act, to FERC, a state Public Utility Commission, or any law enforcement agency is entitled to the protections of Sec. 821.

(d) **Penalties.** Any person who violates this section shall be subject to:

(1) Disgorgement of all profits obtained through the violation; and

(2) Civil penalties of up to 3 times the amount of damages caused by the violation, but not less than $100,000 per violation.

(e) **Effective Date.** This section takes effect on the date of enactment of this Act.

#### Sec. 134. Consumer Protection.

(a) **Universal Service Obligation.** Every residence within the United States must have access to electrical energy at the Backstop Rate. The Backstop Rate shall be established by FERC, reviewed annually, and set at a level sufficient to cover the reasonable cost of service by the provider of last resort.

(b) **Default Service.** Consumers who do not affirmatively elect to participate in a Local Energy Market shall receive default service from a provider of last resort, which shall be the successor Infrastructure Company, a municipal entity, or a rural electric cooperative, as determined by the relevant state Public Utility Commission.

(c) **Billing Transparency.** All energy bills must itemize: (1) the source or sources of energy consumed, by generation type; (2) the market price or prices paid; (3) a comparison to the Backstop Rate; (4) any surcharges, including the Universal Energy Service Fund surcharge and any transition charges; and (5) the consumer's net generation and sales, if any.

(d) **Low-Income Protections.** Low-Income Households shall receive direct energy subsidies funded by the Universal Energy Service Fund established under Sec. 135, replacing current rate-based cross-subsidies. Subsidies shall be sufficient to ensure that no Low-Income Household pays more than 6 percent of its gross household income for electrical energy.

(e) **Effective Date.** This section takes effect 3 years after the date of enactment of this Act.

#### Sec. 135. Universal Energy Service Fund (UESF).

(a) **Establishment.** There is established in the Treasury of the United States a fund to be known as the Universal Energy Service Fund, administered by FERC.

(b) **Funding.** The UESF shall be funded by a per-kilowatt-hour surcharge on all Energy Transactions within the Macro-Mesh. The initial surcharge shall be $0.001 per kilowatt-hour, adjusted annually by FERC based on fund adequacy, but in no event to exceed $0.005 per kilowatt-hour (both figures adjusted annually by CPI-U pursuant to Sec. 901).

(c) **Disbursement.** UESF funds shall be disbursed to providers of last resort to cover the difference between their documented cost of providing default service and revenues received from the Backstop Rate and Low-Income Household subsidies.

(d) **Audit and Reporting.** FERC shall conduct an annual audit of the UESF and publish a public report detailing all receipts, disbursements, and fund balances within 90 days of the end of each fiscal year.

(e) **Sunset.** The UESF surcharge shall terminate when Backstop Rate subsidies disbursed from the fund fall below $100,000,000 per year (adjusted by CPI-U pursuant to Sec. 901) for 3 consecutive fiscal years.

(f) **Effective Date.** This section takes effect 3 years after the date of enactment of this Act.

---

## Part II: State-Level Reform

### Title 4 — Model State Enabling Act

*Commentary: This title is a model act for adoption by state legislatures, similar to the Uniform Commercial Code. States that adopt a substantially similar act qualify for priority access to federal Microgrid Deployment Fund grants under Sec. 612.*

#### Sec. 211. Utility Restructuring.

(a) **Mandatory Functional Separation.** Each investor-owned utility operating within the state shall complete functional separation into the following entities within 5 years after the date of enactment of this state act:

(1) **Infrastructure Company**: Owns and maintains physical distribution assets, Converter Nodes, and backbone infrastructure. Regulated as a common carrier with a rate-of-return on maintenance expenditures, not on new capital investment.

(2) **Market Company**: Operates Local Energy Markets, metering systems, and settlement processes. Regulated as an independent market operator, subject to annual independent audit.

(3) **Generation Company**: Owns and operates generation assets and competes in energy markets as a generator. Fully deregulated with no guaranteed rate of return and no special privileges.

(b) **Corporate Separation.** The Infrastructure Company, Market Company, and Generation Company shall be separate legal entities with separate books and records, separate officers and directors (subject to the interlocking directorate prohibition of Sec. 853), and separate debt and equity structures.

(c) **Effective Date.** Functional separation plans shall be filed with the state Public Utility Commission within 2 years after the date of enactment of this state act.

#### Sec. 212. Public Utility Commission Reform.

(a) **Restructured Mandate.** State Public Utility Commissions are restructured:

(1) **From**: Setting rates and approving utility capital expenditures.

(2) **To**: Ensuring fair market operation, certifying Microgrids (in coordination with FERC), enforcing safety standards, and protecting vulnerable consumers.

(b) **Expertise Requirement.** Each state Public Utility Commission shall include at least one commissioner with demonstrated expertise in distributed energy systems, microgrids, or power electronics technology.

(c) **Intervenor Funding.** State Public Utility Commission proceedings shall be accessible to non-utility participants. The Commission shall provide intervenor funding, recoverable as a cost of regulation, to consumer advocacy organizations, environmental justice organizations, and community groups that participate substantively in proceedings.

(d) **Effective Date.** This section takes effect 1 year after the date of enactment of this state act.

#### Sec. 213. Municipal and Community Empowerment.

(a) **Municipal Microgrids.** Municipalities have the explicit right to form municipal Microgrids and energy districts, and to issue municipal bonds for Microgrid infrastructure financing.

(b) **Community Choice Aggregation.** Community choice aggregation is authorized in all jurisdictions within the state.

(c) **Rural Electric Cooperatives.** Rural electric cooperatives that meet the technical requirements of Sec. 121(a)(2) or (3) are granted automatic Tier 2 or Tier 3 Microgrid certification, as applicable, upon application.

(d) **Tribal Sovereignty.** Tribal nations have sovereign authority to establish their own Microgrid systems and to interconnect with the Macro-Mesh on equal terms with all other Qualified Participants.

(e) **Effective Date.** This section takes effect on the date of enactment of this state act.

#### Sec. 214. Property and Land Use.

(a) **Generation Access Rights.** No zoning law, land use regulation, or building code may prohibit rooftop solar, small wind (rated capacity of 100 kW or less), or battery storage (capacity of 600 kWh or less) in any residential, commercial, or industrial zone. Reasonable aesthetic requirements (such as setbacks and screening) are permitted, provided they do not constitute an Unreasonable Restriction.

(b) **Microgrid Easements.** Microgrid Operators may obtain easements for DC distribution lines through the standard utility easement processes available under state law.

(c) **Building Codes.** The state building code shall be amended within 3 years after the date of enactment of this state act to require, in all new construction: (1) microgrid-ready wiring including a DC bus; (2) bidirectional metering capability; and (3) a storage-ready electrical panel with pre-wired connections for battery systems.

(d) **Effective Date.** This section takes effect 1 year after the date of enactment of this state act.

---

### Title 5 — Model State Transition Act

#### Sec. 221. Stranded Asset Recovery.

(a) **Eligibility.** Utilities may recover Prudently Incurred Costs of existing assets over a transition period of 15 years, commencing on the date on which the utility completes functional separation under Sec. 211.

(b) **Recovery Mechanism.** Recovery shall be through a declining, non-bypassable charge on all Energy Transactions within the utility's former service territory. The charge shall be calculated as follows:

(1) An independent auditor selected by the state Public Utility Commission (and funded by the utility) shall determine the remaining book value of all eligible stranded assets as of the date of functional separation.

(2) The remaining book value shall be recovered on a straight-line depreciation basis over the 15-year transition period, declining annually by one-fifteenth of the initial valuation.

(3) Utilities may recover a return OF the eligible stranded asset value but may not earn a return ON stranded assets during the recovery period.

(c) **Exclusions.** The following are not eligible for stranded asset recovery:

(1) Any investment that does not qualify as a Prudently Incurred Cost under Sec. 001(p);

(2) Any fossil-fuel-fired generation facility whose construction commenced after January 1, 2025;

(3) Any investment that was the subject of fraud or self-dealing.

(d) **Ratepayer Advocate.** The state Public Utility Commission shall appoint or fund an independent ratepayer advocate with standing to challenge any asset valuation under this section. The ratepayer advocate may retain independent appraisers and auditors at the utility's expense.

(e) **Termination.** The non-bypassable transition charge terminates at the end of the 15-year recovery period or upon full recovery of eligible stranded costs, whichever occurs first.

(f) **Effective Date.** This section takes effect upon the filing of a utility's functional separation plan under Sec. 211(c).

#### Sec. 222. Workforce Transition.

(a) **Workforce Transition Fund.** There is established a Workforce Transition Fund, financed by a surcharge on Energy Transactions within the former service territory of each restructured utility, in an amount determined by the state Public Utility Commission but not to exceed $0.0005 per kilowatt-hour (adjusted annually by CPI-U pursuant to Sec. 901).

(b) **Permitted Uses.** The Fund shall be used for:

(1) Retraining programs for displaced utility workers in microgrid installation, operation, maintenance, power electronics, and related fields;

(2) Relocation assistance for displaced workers;

(3) Bridge salary payments of up to 2 years for displaced workers enrolled in approved retraining programs; and

(4) Administration of the Fund.

(c) **Priority Hiring.** Microgrid Operators, Converter Node Operators, Infrastructure Companies, and Market Companies operating in a former utility service territory shall give hiring preference to displaced utility workers for a period of 5 years following functional separation, provided such workers are qualified or enrolled in a qualifying retraining program.

(d) **Pension Obligations.** Pension obligations of restructured utilities are guaranteed by the state and backed by the Workforce Transition Fund.

(e) **Effective Date.** This section takes effect upon completion of functional separation under Sec. 211.

#### Sec. 223. Phased Implementation.

(a) The transition shall proceed according to the following phases, measured from the date of enactment of this state act:

(1) **Years 1 through 3**: Legal framework enacted; standards development begins; pilot Microgrids funded; utility functional separation plans filed.

(2) **Years 3 through 5**: Utility functional separation completed; interconnection rights take full effect; first Community Microgrids come online; Local Energy Markets begin pilot operations.

(3) **Years 5 through 10**: Broad Microgrid deployment; Converter Node mesh buildout; Local Energy Markets operational statewide.

(4) **Years 10 through 20**: Full transition; stranded asset recovery winding down; legacy AC grid progressively decommissioned or converted to DC.

(b) **Effective Date.** This section takes effect on the date of enactment of this state act.

---

### Title 6 — Existing Contracts and Agreements

#### Sec. 231. Existing Power Purchase Agreements.

(a) Power purchase agreements in effect as of the date of enactment of this Act shall be honored through their stated term and shall not be subject to early termination by reason of this Act.

(b) Upon expiration of an existing power purchase agreement, any renewal or successor agreement shall comply with the requirements of this Act.

#### Sec. 232. Existing Franchise Agreements.

(a) Franchise agreements between utilities and municipalities are superseded by this Act to the extent they conflict with the open access, interconnection, and restructuring provisions of this Act.

(b) Franchise fees may continue to be collected during the transition period as part of the stranded asset recovery mechanism under Sec. 221, and shall terminate upon the earlier of (1) the expiration of the franchise agreement or (2) the end of the 15-year stranded asset recovery period.

#### Sec. 233. Existing Interconnection Agreements.

(a) Interconnection agreements in effect as of the date of enactment of this Act are grandfathered and remain in effect.

(b) All grandfathered interconnection agreements must be brought into compliance with the standards established under this Act within 5 years after the date of enactment of this Act.

(c) The cost of compliance modifications required by this subsection shall be borne by the grid operator and shall be recoverable as a Prudently Incurred Cost.

#### Sec. 234. Existing Net Metering Agreements.

(a) Net metering agreements in effect as of the date of enactment of this Act shall be honored through their stated term.

(b) Any participant in an existing net metering agreement may elect to transition to market-based compensation under a Local Energy Market at any time by providing 30 days' written notice. Such election is irrevocable.

#### Sec. 235. Effective Date.

This title takes effect on the date of enactment of this Act.

---

## Part III: Local and Municipal Framework

### Title 7 — Microgrid District Ordinance (Model)

*Commentary: This title is a model municipal ordinance for adoption by local governments.*

#### Sec. 311. Energy Innovation Districts.

(a) A municipality may designate Energy Innovation Districts by ordinance, within which:

(1) New construction must be Microgrid-connected (not legacy grid-connected);

(2) DC distribution infrastructure is installed in public rights-of-way by the Infrastructure Company or a municipal utility;

(3) Local Energy Markets are permitted and encouraged; and

(4) Streamlined permitting applies for generation and storage installations.

(b) **Effective Date.** This section takes effect upon adoption by the municipality.

#### Sec. 312. Community Microgrid Districts.

(a) A group of not fewer than 10 contiguous property owners may petition the municipality to form a Community Microgrid District.

(b) Upon approval by the municipal governing body, the District may:

(1) Install shared generation and storage facilities;

(2) Operate a Local Energy Market among members;

(3) Negotiate interconnection with adjacent Microgrids;

(4) Access municipal bonding authority for infrastructure financing; and

(5) Elect a Community Microgrid Board to govern the District (one member, one vote — not proportional to generation capacity or energy consumption).

(c) **Effective Date.** This section takes effect upon adoption by the municipality.

#### Sec. 313. Permitting Reform.

(a) **Over-the-Counter Permits.** Residential generation and storage installations with aggregate capacity below 25 kilowatts shall receive over-the-counter permits, issued at the time of application without prior review, subject to post-installation inspection.

(b) **5-Day Turnaround.** Commercial installations with aggregate capacity below 500 kilowatts shall receive permit decisions within 5 business days of a complete application.

(c) **30-Day Turnaround.** Community Microgrid infrastructure shall receive permit decisions within 30 calendar days of a complete application.

(d) **Fee Cap.** Permit fees for installations under this section shall not exceed the municipality's documented cost of permit review and inspection. No municipality may impose permit fees that generate revenue in excess of the costs of the permitting program.

(e) **Deemed Approved.** If the municipality fails to issue a permit decision within the timeframes specified in subsections (a) through (c), the permit is deemed approved.

(f) **Effective Date.** This section takes effect upon adoption by the municipality.

---

## Part IV: Liability and Insurance

### Title 8 — Liability Framework

#### Sec. 411. Microgrid Operator Liability.

(a) Microgrid Operators are liable for power quality and safety within their Microgrid.

(b) Liability for power quality and safety issues arising at or caused by the interconnection between Microgrids falls on the Converter Node Operator.

(c) **Strict Liability.** A Microgrid Operator or Converter Node Operator is strictly liable (without regard to fault) for: (1) fire caused by equipment failure within the Microgrid or at a Converter Node; and (2) electrocution or electrical injury caused by improperly installed or maintained equipment.

(d) **Negligence Standard.** A negligence standard applies to: (1) power quality issues; (2) market settlement disputes; and (3) service interruptions.

#### Sec. 412. Device Manufacturer Liability.

(a) Manufacturers of Grid-Connected Devices are liable for defects under applicable product liability law.

(b) **Rebuttable Presumption.** Compliance with the Common Interoperability Protocol and applicable UL, IEEE, and NIST standards creates a rebuttable presumption of adequate design for purposes of product liability claims.

(c) **Cybersecurity Defects.** Cybersecurity vulnerabilities in Grid-Connected Devices that foreseeably cause grid disruption, data breach, or physical harm are treated as product defects for purposes of product liability law.

#### Sec. 413. Insurance Requirements.

(a) **Tier 1 Microgrids.** Covered under standard homeowner's or commercial property insurance policies. No insurer may exclude Microgrid equipment from coverage under a standard property insurance policy. Minimum coverage: replacement cost of installed equipment.

(b) **Tier 2 Microgrids.** Must carry dedicated Microgrid liability insurance with a minimum policy limit of $5,000,000 per occurrence (adjusted annually by CPI-U pursuant to Sec. 901).

(c) **Tier 3 Microgrids.** Must carry dedicated Microgrid liability insurance with a minimum policy limit of $50,000,000 per occurrence (adjusted annually by CPI-U pursuant to Sec. 901).

(d) **Converter Node Operators.** Must carry infrastructure liability insurance with a minimum policy limit of $100,000,000 per occurrence (adjusted annually by CPI-U pursuant to Sec. 901).

(e) **Federal Reinsurance Backstop.** The Secretary of the Treasury, in consultation with FERC, shall establish a federal reinsurance backstop for catastrophic grid events, modeled on the Terrorism Risk Insurance Act of 2002 (TRIA) (Pub. L. 107-297). The backstop shall cover aggregate losses exceeding $1,000,000,000 (adjusted annually by CPI-U) from a single grid event or series of related events.

(f) **Nuclear Exception.** Liability for nuclear incidents at Microgrids containing nuclear generation sources is governed exclusively by the Price-Anderson Nuclear Industries Indemnity Act (42 U.S.C. Sec. 2210), not by this section. See Sec. 531.

#### Sec. 414. Effective Date.

This title takes effect 2 years after the date of enactment of this Act.

---

## Part V: Cybersecurity

### Title 9 — Grid Cybersecurity Act

#### Sec. 511. Security Standards.

(a) All Grid-Connected Devices must meet minimum cybersecurity standards developed by NIST in coordination with the EPSB and CISA.

(b) Standards shall cover, at minimum: authentication, encryption of data in transit and at rest, secure firmware update mechanisms, vulnerability disclosure processes, and incident reporting.

(c) **Tiered Requirements.** Cybersecurity requirements are tiered based on device criticality:

(1) **Critical** (Converter Nodes, market systems, Microgrid controllers for Tier 3 Microgrids): Continuous monitoring by a security operations center; annual penetration testing by an independent third party; incident reporting to CISA within 24 hours of detection.

(2) **Important** (Microgrid controllers for Tier 2 Microgrids, large storage systems exceeding 1 MWh): Quarterly vulnerability scanning; incident reporting to CISA within 72 hours of detection.

(3) **Standard** (residential devices, Tier 1 Microgrid controllers): Secure-by-default configuration with no default passwords; automatic security updates enabled by default; incident reporting within 30 days.

#### Sec. 512. Incident Response.

(a) **Regional Cybersecurity Coordinators.** Each Regional Mesh Coordinator shall maintain a cybersecurity coordination center responsible for threat intelligence sharing, incident coordination, and emergency response within its Region.

(b) **Mandatory Reporting.** All operators of Grid-Connected Devices classified as Critical or Important must report cybersecurity incidents to CISA and the relevant Regional Mesh Coordinator within the timeframes specified in Sec. 511(c).

(c) **Islanding as Default Response.** The default response to a detected intrusion of a Microgrid control system is islanding of the compromised Microgrid, limiting the blast radius of the compromise. The Microgrid shall remain islanded until the intrusion is contained and remediated.

(d) **Emergency Islanding Authority.** FERC, acting through the relevant Regional Mesh Coordinator, may order emergency islanding of any Microgrid during an active cyber attack affecting the Macro-Mesh.

#### Sec. 513. Supply Chain Security.

(a) Grid-Connected Devices manufactured by entities domiciled in, or subject to the jurisdiction of, foreign adversary nations (as designated by the Secretary of Commerce pursuant to 15 C.F.R. Part 7 or successor regulation) must undergo enhanced security review by CISA before interconnection to any Tier 2 or Tier 3 Microgrid or any Converter Node.

(b) Critical infrastructure components, including Converter Nodes and market clearing systems, must be manufactured or assembled in the United States or in nations that are parties to a mutual defense treaty with the United States.

(c) **Bill of Materials.** All manufacturers of Grid-Connected Devices shall provide a software bill of materials (SBOM) and a hardware bill of materials (HBOM) for each device, in a format prescribed by CISA.

#### Sec. 514. Effective Date.

This title takes effect 2 years after the date of enactment of this Act.

---

### Title 10 — Nuclear Regulatory Provisions

#### Sec. 531. NRC Jurisdiction.

(a) Small Modular Reactors (SMRs) and any other nuclear generation sources operating within Microgrids remain under the exclusive jurisdiction of the Nuclear Regulatory Commission (NRC) for all matters relating to nuclear safety, licensing, radioactive materials, and decommissioning.

(b) Nothing in this Act limits, supersedes, or modifies the authority of the NRC under the Atomic Energy Act of 1954 (42 U.S.C. Sec. 2011 et seq.) or the Energy Reorganization Act of 1974 (42 U.S.C. Sec. 5801 et seq.).

#### Sec. 532. Streamlined Licensing for Factory-Built SMRs.

(a) The NRC is directed to promulgate, within 3 years after the date of enactment of this Act, a streamlined licensing pathway for factory-built, type-certified SMRs, modeled on the type certification process used by the Federal Aviation Administration for aircraft under 14 C.F.R. Part 21.

(b) The streamlined pathway shall provide that:

(1) A factory-built SMR design that receives type certification may be deployed at any qualifying site without a full, site-specific construction permit, subject to site-specific environmental and safety review;

(2) Site-specific review shall be limited to seismic suitability, cooling water or air availability, emergency planning zone adequacy, and compatibility with the host Microgrid; and

(3) The NRC shall complete site-specific review within 18 months of a complete application for a type-certified design.

#### Sec. 533. Security Requirements for Nuclear-Containing Microgrids.

(a) Any Microgrid containing a nuclear generation source must maintain:

(1) Enhanced physical security meeting 10 C.F.R. Part 73 requirements;

(2) A cybersecurity plan approved by the NRC under 10 C.F.R. 73.54 (or successor regulation); and

(3) A dedicated armed response capability meeting NRC requirements for the applicable reactor type.

(b) These requirements are in addition to, and not in lieu of, the cybersecurity requirements of Title 9.

#### Sec. 534. Liability.

Nuclear incidents at Microgrids containing nuclear generation sources are governed by the Price-Anderson Nuclear Industries Indemnity Act (42 U.S.C. Sec. 2210). The general liability provisions of Title 8 do not apply to nuclear incidents. All other non-nuclear liability provisions of Title 8 apply to nuclear-containing Microgrids.

#### Sec. 535. Effective Date.

This title takes effect on the date of enactment of this Act.

---

## Part VI: Transition Incentives

### Title 11 — Federal Incentive Structure

#### Sec. 611. Tax Incentives.

(a) **Microgrid Investment Tax Credit (MITC).** There is allowed as a credit against the tax imposed by subtitle A of the Internal Revenue Code of 1986 an amount equal to 30 percent of the qualified Microgrid infrastructure investment placed in service during the taxable year. Qualified investments include generation, storage, DC distribution, and Converter Node equipment.

(b) **Community Microgrid Bonus.** An additional 10 percent credit (for a total of 40 percent) is allowed for Microgrid projects that serve communities in which 50 percent or more of households are low-to-moderate income (household income at or below 80 percent of area median income).

(c) **Environmental Justice Bonus.** An additional 15 percent credit (cumulative with the Community Microgrid Bonus, for a potential total of 55 percent) is allowed for Microgrid projects located in communities that score in the top 25th percentile for environmental justice burden as determined by EPA's EJScreen tool (or successor tool). See Sec. 841 for additional environmental justice provisions.

(d) **Accelerated Depreciation.** All Microgrid equipment is eligible for 5-year Modified Accelerated Cost Recovery System (MACRS) depreciation under Section 168 of the Internal Revenue Code, regardless of the equipment's useful life.

(e) **Tax-Exempt Microgrid Bonds.** Municipal and Community Microgrids may issue tax-exempt bonds under Section 142 of the Internal Revenue Code for Microgrid infrastructure.

(f) **Effective Date.** This section takes effect for taxable years beginning after the date of enactment of this Act.

#### Sec. 612. Direct Funding.

(a) **Microgrid Deployment Fund.** There is authorized to be appropriated $50,000,000,000 (adjusted by CPI-U from the base year of enactment pursuant to Sec. 901) over 10 fiscal years for:

(1) Pilot projects in diverse geographies and contexts;

(2) Converter Node buildout for the inter-Microgrid Macro-Mesh;

(3) Standards development and testing;

(4) Workforce training programs under Sec. 222; and

(5) Technical assistance for communities and municipalities.

(b) **Rural Microgrid Initiative.** A dedicated funding stream within the Microgrid Deployment Fund shall provide not less than 20 percent of total Fund appropriations for rural, tribal, and remote communities where grid extension is expensive and unreliable.

(c) **Resilience Grants.** Priority funding shall be provided to communities that have experienced a major grid failure event (wildfire, hurricane, ice storm, or equivalent) within the 10 years preceding the date of application.

(d) **Environmental Justice Priority.** Communities qualifying under Sec. 841(a) shall receive priority access to Microgrid Deployment Fund grants.

(e) **Effective Date.** Appropriations under this section are authorized beginning in the first fiscal year following the date of enactment of this Act.

#### Sec. 613. Regulatory Incentives.

(a) **Fast-Track Environmental Review.** Microgrid projects qualifying for categorical exclusion under Sec. 711(a) shall receive environmental review determinations within 30 calendar days.

(b) **Federal Permitting Preemption.** For projects on federal land or receiving federal funding under this Act, federal permitting requirements preempt conflicting state or local permitting requirements that constitute Unreasonable Restrictions.

(c) **Interconnection Guarantee.** If any entity delays interconnection of a Qualified Participant beyond 90 calendar days in violation of Sec. 113, the Department of Energy shall reimburse the applicant for documented costs of temporary standalone operation, up to $50,000 per applicant (adjusted annually by CPI-U pursuant to Sec. 901), recoverable by the Department from the delaying entity.

(d) **Effective Date.** This section takes effect 1 year after the date of enactment of this Act.

---

## Part VII: Governance

### Title 12 — Institutional Architecture

#### Sec. 711. Federal Institutions.

(a) The following federal institutions have roles under this Act:

| Institution | Role under this Act |
|-------------|---------------------|
| **FERC** (restructured per Sec. 114) | Open access enforcement, market oversight, dispute resolution, UESF administration |
| **Energy Protocol Standards Body (EPSB)** (established per Sec. 123) | Develop and maintain the Common Interoperability Protocol |
| **NIST** | Cybersecurity standards for Grid-Connected Devices (per Sec. 511) |
| **DOE** | R&D funding, pilot programs, workforce development, Microgrid Deployment Fund |
| **Federal Interconnection Ombudsman** (established per Sec. 113(d)) | Resolve interconnection disputes, enforce 90-day timeline |
| **NRC** | Nuclear safety and licensing for SMRs in Microgrids (per Title 10) |
| **CISA** | Cybersecurity incident coordination, supply chain review (per Title 9) |
| **EPA** | Environmental justice screening (per Sec. 841) |

#### Sec. 712. Regional Institutions.

(a) **Regional Mesh Coordinators** are successor entities to existing ISOs and RTOs, certified by FERC. Each Regional Mesh Coordinator shall:

(1) Provide inter-Microgrid market transparency within its Region;

(2) Coordinate reliability across the Macro-Mesh within its Region;

(3) Maintain a Regional cybersecurity coordination center (per Sec. 512);

(4) Fund an independent Public Energy Advocate with standing to intervene in all proceedings before the Regional Mesh Coordinator, state PUCs, and FERC (per Sec. 833);

(5) Operate across state lines under interstate compacts as authorized by Sec. 861; and

(6) Not dispatch generation or direct power flows except during declared emergencies under Sec. 801.

(b) **Regional Transition Authorities** shall be established by the relevant state or states to manage utility restructuring, stranded asset recovery, and workforce transition within each Region.

#### Sec. 713. State Institutions.

(a) **State Public Utility Commissions** (restructured per Sec. 212) shall be responsible for Microgrid certification (in coordination with FERC), consumer protection above federal minimums, and Infrastructure Company rate-setting.

(b) **State Energy Offices** shall administer state-level incentive programs, coordinate building code updates under Sec. 214(c), and oversee permitting reform.

#### Sec. 714. Local Institutions.

(a) **Municipal Energy Districts** established under Sec. 311 provide local Microgrid governance, permitting, and community engagement.

(b) **Community Microgrid Boards** established under Sec. 312(b)(5) provide democratic governance of Community Microgrids. Board members are elected by member-owners on a one-member, one-vote basis.

---

### Title 13 — Democratic Accountability and Anti-Regulatory-Capture Provisions

#### Sec. 731. EPSB Governance Accountability.

(a) The EPSB board must include elected consumer representatives as specified in Sec. 123(b)(1).

(b) All EPSB technical proceedings and board meetings shall be open to the public, with minutes published within 14 days.

#### Sec. 732. Community Microgrid Board Governance.

Community Microgrid Boards are elected by member-owners on a one-member, one-vote basis. No proxy voting based on generation capacity or energy consumption is permitted.

#### Sec. 733. Market Transparency.

All market clearing data, including prices, volumes, and congestion information, for Local Energy Markets and inter-Microgrid markets shall be published in real-time and be freely accessible to the public.

#### Sec. 734. Public Audits.

All entities receiving federal Microgrid funding under this Act shall undergo annual public audits. Audit results shall be published within 120 days of the end of each fiscal year.

#### Sec. 735. Revolving Door Restrictions.

(a) **FERC.** No person who served as a FERC commissioner or in a Senior Executive Service position at FERC may accept employment with, serve as a consultant to, or receive compensation from any entity regulated by FERC under this Act for a period of 5 years after leaving FERC service.

(b) **State PUCs.** No person who served as a state Public Utility Commissioner may accept employment with, serve as a consultant to, or receive compensation from any entity regulated by the PUC for a period of 3 years after leaving PUC service.

(c) **Former Utility Executives.** No person who served as an officer or director of an investor-owned utility may serve as a FERC commissioner, a state Public Utility Commissioner, or on the board of a Regional Mesh Coordinator for a period of 5 years after leaving utility service.

(d) **Penalties.** Violations of this section are punishable by disgorgement of all compensation received in violation, plus a civil penalty of up to $250,000 (adjusted annually by CPI-U pursuant to Sec. 901).

#### Sec. 736. Transparency of Regulatory Contacts.

(a) All meetings, telephone calls, and written communications between regulators (FERC commissioners and staff, state PUC commissioners and staff, Regional Mesh Coordinator officers and staff) and representatives of regulated entities must be logged in a public register.

(b) Logs must include the date, participants, and subject matter of the communication, and must be published within 48 hours of the communication.

(c) Ex parte communications regarding pending proceedings are prohibited and subject to sanctions, including invalidation of the resulting regulatory action.

#### Sec. 737. Automatic Sunset and Review of Regulations.

(a) Every major regulation issued by FERC, the EPSB, or any other federal agency under the authority of this Act must be reviewed by the issuing agency every 5 years from the date of issuance.

(b) If a regulation is not affirmatively renewed following review, it expires 6 months after the review deadline.

(c) The review process shall include a public comment period of not less than 60 days.

#### Sec. 738. Standing to Challenge Regulations.

Any Qualified Participant, any consumer of electrical energy, or any organization representing such persons has standing to challenge any regulation issued under this Act as inconsistent with the open-access, non-discrimination, and consumer protection principles of this Act.

#### Sec. 739. Effective Date.

This title takes effect on the date of enactment of this Act, except that Sec. 735 applies to persons who leave regulated positions after the date of enactment.

---

## Part VIII: Enforcement, Judicial Review, and Emergency Powers

### Title 14 — Enforcement Mechanisms

#### Sec. 811. Administrative Enforcement.

(a) **FERC Enforcement.** FERC has authority to investigate, hold hearings, and impose administrative penalties for violations of this Act that fall within its jurisdiction, including violations of:

(1) Open access requirements (Sec. 111);
(2) Interconnection rights (Sec. 113);
(3) CIP compliance requirements (Sec. 123);
(4) Market rules (Secs. 131-132);
(5) Anti-manipulation provisions (Sec. 133); and
(6) Converter Node standards (Sec. 122).

(b) **Complaint Process.** Any person may file a complaint with FERC alleging a violation of this Act. FERC shall acknowledge the complaint within 10 business days and issue a preliminary determination within 90 days.

(c) **Investigation.** FERC may initiate investigations on its own motion or upon complaint. FERC may issue subpoenas for documents and testimony and may compel cooperation under penalty of contempt.

(d) **Administrative Penalties.** FERC may impose administrative penalties of up to $1,000,000 per violation per day (adjusted annually by CPI-U pursuant to Sec. 901) for knowing violations of this Act.

(e) **State Enforcement.** State Public Utility Commissions have enforcement authority over violations of the Model State Enabling Act (Title 4) and Model State Transition Act (Title 5) as adopted by each state, subject to federal preemption where this Act provides.

#### Sec. 812. Private Right of Action.

(a) **Right to Sue.** Any person harmed by a violation of the interconnection rights (Sec. 113), non-discrimination requirements (Sec. 111(a)(2)), consumer protection provisions (Sec. 134), data privacy provisions (Sec. 822), or anti-retaliation provisions (Sec. 821) may bring a civil action in federal district court.

(b) **Standing.** Any Qualified Participant, any consumer of electrical energy, or any Microgrid Operator who suffers economic harm, privacy harm, or denial of rights under this Act has standing to bring an action under this section.

(c) **Remedies.** A court may award:

(1) Injunctive relief, including mandatory interconnection;

(2) Actual damages;

(3) Statutory damages of $1,000 per violation per day (adjusted annually by CPI-U pursuant to Sec. 901) for the period of the violation, at the election of the plaintiff in lieu of actual damages;

(4) Reasonable attorney's fees and costs for a prevailing plaintiff; and

(5) Such other relief as the court deems just and proper.

(d) **Statute of Limitations.** An action under this section must be commenced within 3 years after the date of the violation, or within 3 years after the date on which the plaintiff knew or reasonably should have known of the violation, whichever is later.

(e) **No Preemption of State Remedies.** This section does not preempt any remedy available under state law.

#### Sec. 813. Judicial Review.

(a) **Original Jurisdiction.** Federal district courts have original jurisdiction over civil actions arising under this Act, except as provided in subsection (b).

(b) **Challenges to FERC Regulations.** Challenges to regulations promulgated by FERC under this Act shall be brought in the United States Court of Appeals for the District of Columbia Circuit, consistent with 16 U.S.C. Sec. 825l.

(c) **Challenges to State PUC Actions.** Challenges to state Public Utility Commission actions taken under the Model State Enabling Act or Model State Transition Act shall be brought in the courts of the relevant state, provided that federal district courts have jurisdiction over claims arising under federal law, including claims that state PUC actions violate federal rights established by this Act.

(d) **Standard of Review.**

(1) FERC technical determinations are reviewed under the arbitrary and capricious standard of 5 U.S.C. Sec. 706(2)(A).

(2) Constitutional questions arising under this Act are reviewed de novo.

(3) Questions of statutory interpretation of this Act are reviewed de novo.

(e) **Exhaustion.** A party must exhaust available administrative remedies before seeking judicial review, except that:

(1) No exhaustion is required for constitutional challenges; and

(2) A party may seek emergency injunctive relief in federal district court at any time upon a showing of irreparable harm.

#### Sec. 814. Effective Date.

This title takes effect on the date of enactment of this Act.

---

### Title 15 — Whistleblower and Anti-Retaliation Protections

#### Sec. 821. Whistleblower Protections.

(a) **Protected Activity.** No employer, Microgrid Operator, Converter Node Operator, utility, Infrastructure Company, Market Company, Generation Company, or any other person may discharge, demote, suspend, threaten, harass, or in any manner discriminate against any individual because such individual:

(1) Reported or is about to report a violation of this Act to FERC, a state Public Utility Commission, the Department of Justice, or any other law enforcement or regulatory agency;

(2) Participated in any investigation, hearing, or proceeding under this Act;

(3) Objected to or refused to participate in any activity that the individual reasonably believed to be a violation of this Act; or

(4) Exercised any right established by this Act.

(b) **Remedies for Retaliation.** An individual subjected to retaliation in violation of this section may bring an action in federal district court and may recover:

(1) Reinstatement to the position held before the retaliation;

(2) Treble back pay;

(3) Compensatory damages, including damages for emotional distress;

(4) Punitive damages; and

(5) Reasonable attorney's fees and costs.

(c) **Statute of Limitations.** An action for retaliation must be commenced within 3 years after the date of the retaliatory action.

#### Sec. 822. Data Privacy and Ownership.

(a) **Ownership.** Real-time and historical energy usage data generated by a consumer's Grid-Connected Devices is the property of the consumer, not of the Microgrid Operator, Market Company, Infrastructure Company, or any other entity.

(b) **Consent for Sharing.** Energy usage data may be shared with third parties only with the explicit, informed, opt-in consent of the consumer. Consent must be specific to each third party and each purpose, and may be revoked at any time.

(c) **Aggregated Data.** Aggregated and anonymized data (aggregated across a minimum of 15 consumers such that no individual consumer's usage pattern is identifiable) may be published for market transparency purposes without individual consent.

(d) **Restrictions on Use.** Granular usage data (sub-hourly resolution or finer) may not be used for non-energy purposes, including but not limited to insurance underwriting, employment decisions, credit scoring, or law enforcement surveillance, without a warrant issued upon probable cause by a court of competent jurisdiction.

(e) **Data Retention.** Raw, consumer-identifiable usage data shall be deleted within 3 years after collection. Aggregated, anonymized data may be retained indefinitely.

(f) **Data Portability.** Consumers have the right to export their energy usage data in a standard, machine-readable format specified by the EPSB. Microgrid Operators and Market Companies must provide data export within 30 days of a consumer request, at no charge.

(g) **Data Breach Penalties.** Any entity that experiences a breach of consumer energy usage data shall comply with applicable state data breach notification laws and, in addition, shall pay a minimum penalty of $100 per consumer affected (adjusted annually by CPI-U pursuant to Sec. 901), to be deposited in the UESF.

(h) **Effective Date.** This section takes effect 2 years after the date of enactment of this Act.

---

### Title 16 — Emergency Powers

#### Sec. 801. Declaration and Scope of Energy Emergencies.

(a) An energy emergency may be declared by:

(1) The President of the United States, for a national or multi-regional emergency;

(2) A state Governor, for an emergency within that state, subject to FERC coordination; or

(3) FERC, for an emergency affecting one or more Regions.

(b) **Emergency Powers.** During a declared energy emergency:

(1) FERC may order mandatory interconnection of islanded Microgrids to the Macro-Mesh;

(2) FERC may impose temporary price caps on Energy Transactions within affected Regions;

(3) Regional Mesh Coordinators may override Local Energy Market clearing to direct power to critical loads, including hospitals, water treatment facilities, wastewater treatment facilities, emergency services facilities, and communications infrastructure;

(4) Microgrids serving critical infrastructure (as defined in Presidential Policy Directive 21) may not voluntarily island unless their own critical loads are threatened; and

(5) Converter Node Operators must make all available capacity accessible at cost-based rates.

(c) **Duration and Renewal.** Emergency powers under this section expire automatically 30 calendar days after declaration unless renewed by the declaring authority. Each renewal may not exceed 30 days. There is no limit on the number of renewals, but each renewal must be accompanied by a written finding that the emergency conditions persist.

(d) **Post-Hoc Review.** All actions taken under emergency powers are subject to judicial review in federal district court. Any person adversely affected by an emergency action may bring suit within 1 year after the termination of the emergency.

(e) **Compensation.** Any Microgrid Operator or Converter Node Operator directed to provide service under emergency powers shall be compensated at its documented cost of service plus a reasonable return, as determined by FERC after the emergency.

(f) **Effective Date.** This section takes effect on the date of enactment of this Act.

---

## Part IX: Environmental Compliance and Environmental Justice

### Title 17 — NEPA Compliance

#### Sec. 711a. Categorical Exclusions.

(a) The following actions under this Act are categorically excluded from the requirement to prepare an Environmental Assessment or Environmental Impact Statement under the National Environmental Policy Act (42 U.S.C. Sec. 4321 et seq.):

(1) Tier 1 Residential Microgrids;

(2) Rooftop solar installations on existing structures;

(3) Battery storage installations with a capacity of 10 MWh or less;

(4) DC distribution infrastructure installed within existing rights-of-way; and

(5) Replacement or upgrade of existing Grid-Connected Devices with CIP-compliant equivalents.

(b) **Timeline.** Categorical exclusion determinations shall be issued within 30 calendar days of application.

#### Sec. 711b. Environmental Assessments.

(a) An Environmental Assessment (EA) is required for:

(1) Tier 2 Community Microgrids;

(2) Converter Nodes; and

(3) New electrical distribution infrastructure requiring new rights-of-way.

(b) **Timeline.** Environmental Assessments shall be completed within 6 months of initiation.

#### Sec. 711c. Environmental Impact Statements.

(a) An Environmental Impact Statement (EIS) is required for:

(1) Tier 3 District Microgrids with aggregate generation capacity exceeding 50 MW;

(2) Any project involving nuclear generation (including SMRs), regardless of capacity;

(3) Any project on federal land exceeding 10 acres; and

(4) Any project that a lead federal agency determines may have significant environmental impact.

(b) **Timeline.** Environmental Impact Statements shall be completed within 18 months of initiation.

#### Sec. 711d. Programmatic Environmental Impact Statement.

(a) The Department of Energy shall prepare a Programmatic Environmental Impact Statement (PEIS) for the national Microgrid deployment program under this Act, covering repetitive and geographically dispersed actions that individually may require only categorical exclusions or environmental assessments.

(b) The PEIS shall be completed within 2 years after the date of enactment of this Act.

(c) Individual projects that fall within the scope of the PEIS may tier to the PEIS under 40 C.F.R. Sec. 1508.28 (or successor regulation), reducing the scope and duration of project-level review.

#### Sec. 711e. Effective Date.

This title takes effect on the date of enactment of this Act.

---

### Title 18 — Environmental Justice

#### Sec. 841. Environmental Justice Screening.

(a) **Screening Requirement.** All Microgrid deployment planning under this Act must include environmental justice screening using EPA's EJScreen tool (or a successor tool designated by EPA). A community that scores at or above the 75th percentile nationally on the EJScreen Environmental Justice Index is designated an Environmental Justice Community for purposes of this Act.

(b) **Priority Access.** Environmental Justice Communities receive priority access to Microgrid Deployment Fund grants under Sec. 612(d).

(c) **Enhanced Tax Credit.** Microgrid projects in Environmental Justice Communities receive the Environmental Justice Bonus credit under Sec. 611(c).

(d) **Free Technical Assistance.** The Department of Energy shall provide free technical assistance for Microgrid planning, design, and deployment to Environmental Justice Communities, funded by the Microgrid Deployment Fund.

(e) **Guaranteed Representation.** Any Community Microgrid Board governing a Microgrid that includes an Environmental Justice Community must include at least one board member who is a resident of the Environmental Justice Community.

(f) **Non-Degradation.** No Microgrid project receiving federal funds under this Act may increase the pollution burden (as measured by criteria air pollutants, greenhouse gas emissions, noise, or hazardous waste) in an Environmental Justice Community above the levels existing at the time of project application.

(g) **Effective Date.** This section takes effect 1 year after the date of enactment of this Act.

---

## Part X: Antitrust Provisions

### Title 19 — Energy Antitrust

#### Sec. 851. Merger and Acquisition Review.

(a) Any proposed acquisition of a Converter Node, a Microgrid Operator, or a Market Company is subject to review by the Department of Justice and the Federal Trade Commission under the standards of Section 7 of the Clayton Act (15 U.S.C. Sec. 18).

(b) In addition to Clayton Act standards, any proposed acquisition that would result in a single entity (together with its affiliates) controlling more than 20 percent of Converter Node capacity within a Region, or more than 30 percent of generation capacity within a Region, creates a rebuttable presumption of anticompetitive effect.

#### Sec. 852. Post-Restructuring Acquisition Moratorium.

(a) For a period of 10 years following the completion of functional separation under Sec. 211, a Generation Company (or its affiliates, successors, or assigns) may not acquire, merge with, or obtain a controlling interest in any competing Microgrid Operator within the Generation Company's former service territory.

(b) An Infrastructure Company may not acquire a Market Company, and a Market Company may not acquire a Generation Company, for a period of 10 years following functional separation.

#### Sec. 853. Interlocking Directorates.

(a) No person may simultaneously serve as an officer or director of an Infrastructure Company and an officer or director of a Market Company, a Generation Company, or any Microgrid Operator competing within the same Region.

(b) This prohibition applies to any person who serves in such capacity within 2 years of serving in the other capacity.

#### Sec. 854. Effective Date.

This title takes effect on the date of enactment of this Act.

---

## Part XI: Interstate Compacts

### Title 20 — Interstate Energy Mesh Compacts

#### Sec. 861. Congressional Consent.

(a) Congress hereby consents, pursuant to Article I, Section 10, Clause 3 of the United States Constitution, to any interstate compact entered into by two or more states for the purpose of regional energy mesh coordination, including the establishment of multi-state Regional Mesh Coordinators.

(b) This consent is granted in advance and no separate Congressional approval is required for any individual compact, provided the compact is consistent with the federal minimum standards of this Act.

#### Sec. 862. Compact Requirements.

(a) Interstate compacts under this title must:

(1) Be consistent with all federal requirements of this Act;

(2) Provide for open access and non-discrimination on equal terms with intra-state access;

(3) Establish a governance structure for the multi-state Regional Mesh Coordinator with representation from each participating state; and

(4) Be filed with FERC and the Secretary of Energy.

(b) Interstate compacts may exceed federal minimum standards but may not establish requirements that conflict with or are less protective than the federal requirements of this Act.

#### Sec. 863. Multi-State Operations.

Regional Mesh Coordinators may operate across state lines under interstate compacts authorized by this title, with jurisdiction over inter-Microgrid markets, reliability coordination, and cybersecurity coordination within the compact territory.

#### Sec. 864. Effective Date.

This title takes effect on the date of enactment of this Act.

---

## Part XII: General Provisions

### Title 21 — Inflation Adjustments

#### Sec. 901. Annual Adjustments.

(a) All dollar amounts specified in this Act, including insurance minimums (Sec. 413), penalty amounts (Secs. 811, 812), statutory damages (Sec. 812(c)(3)), permit fee caps (Sec. 313(d)), data breach penalties (Sec. 822(g)), UESF surcharge limits (Sec. 135(b)), Microgrid Deployment Fund authorizations (Sec. 612(a)), revolving door penalties (Sec. 735(d)), and the Interconnection Ombudsman penalty (Sec. 113(d)(3)), shall be adjusted annually on January 1 of each year by the percentage change in the Consumer Price Index for All Urban Consumers (CPI-U), as published by the Bureau of Labor Statistics, from the base year of enactment.

(b) Income thresholds for Low-Income Household protections under Sec. 134(d) shall be adjusted annually by the Department of Health and Human Services poverty guidelines.

(c) FERC shall publish the adjusted dollar amounts in the Federal Register no later than March 1 of each year.

---

### Title 22 — Public Energy Advocate

#### Sec. 833. Public Energy Advocate.

(a) Each Regional Mesh Coordinator shall fund an independent Public Energy Advocate office within its Region.

(b) The Public Energy Advocate shall:

(1) Have standing to intervene in all proceedings before the Regional Mesh Coordinator, FERC, and state Public Utility Commissions within the Region;

(2) Represent the interests of residential consumers and Low-Income Households;

(3) Review and comment on proposed regulations, market rules, and rate changes; and

(4) Publish an annual report on the state of the energy mesh within the Region, including affordability, reliability, and environmental justice metrics.

(c) The Public Energy Advocate shall be appointed by the Governor or Governors of the state or states within the Region, subject to confirmation by the relevant state legislature or legislatures, and may not be removed except for cause.

(d) Funding for the Public Energy Advocate shall be recovered through a surcharge on Converter Node transactions within the Region, not to exceed $0.0001 per kilowatt-hour (adjusted annually by CPI-U pursuant to Sec. 901).

---

### Title 23 — Severability

#### Sec. 911. General Severability.

(a) If any provision of this Act, or the application of any provision to any person or circumstance, is held invalid by a court of competent jurisdiction, the remainder of this Act, and the application of such provision to other persons or circumstances, shall not be affected and shall continue in full force and effect.

#### Sec. 912. Non-Severability of Core Provisions.

(a) Notwithstanding Sec. 911, if the Right to Generate (Sec. 112) or the Right to Interconnect (Sec. 113) is held invalid, unconstitutional, or unenforceable by a final, non-appealable judgment of the Supreme Court of the United States, the entire Act is void.

(b) **Legislative Finding.** Congress finds and declares that the Right to Generate and the Right to Interconnect are the essential, load-bearing provisions of this Act, without which the remaining provisions cannot achieve their intended purpose. The open-architecture energy system described in this Act and in the [System Architecture](../concept/architecture.md) is not viable if the right of individuals and communities to generate and interconnect is not legally guaranteed.

---

### Title 24 — Effective Dates and Enactment

#### Sec. 921. General Effective Date.

Except as otherwise specifically provided in this Act, this Act takes effect on the date of its enactment.

#### Sec. 922. Table of Effective Dates.

The following table summarizes the effective dates of major provisions:

| Provision | Effective Date |
|-----------|---------------|
| Definitions (Part 0) | Date of enactment |
| Energy Commons Declaration (Sec. 111) | Date of enactment |
| Right to Generate (Sec. 112) | 180 days after enactment |
| Right to Interconnect (Sec. 113) | 1 year after enactment |
| FERC Restructuring (Sec. 114) | 1 year after enactment |
| Microgrid Certification (Sec. 121) | 2 years after enactment |
| Converter Node Standards (Sec. 122) | 2 years after enactment |
| EPSB Establishment (Sec. 123) | 1 year after enactment |
| CIP Compliance Mandate (Sec. 123(c)) | 3 years after enactment |
| Local Energy Markets (Sec. 131) | 3 years after enactment |
| Consumer Protection / UESF (Secs. 134-135) | 3 years after enactment |
| Existing Contracts (Title 6) | Date of enactment |
| Liability and Insurance (Title 8) | 2 years after enactment |
| Cybersecurity (Title 9) | 2 years after enactment |
| Nuclear Provisions (Title 10) | Date of enactment |
| Tax Incentives (Sec. 611) | First taxable year after enactment |
| Microgrid Deployment Fund (Sec. 612) | First fiscal year after enactment |
| Anti-Regulatory-Capture (Title 13) | Date of enactment |
| Enforcement / Judicial Review (Titles 14-16) | Date of enactment |
| NEPA Compliance (Title 17) | Date of enactment |
| Environmental Justice (Title 18) | 1 year after enactment |
| Antitrust (Title 19) | Date of enactment |
| Interstate Compacts (Title 20) | Date of enactment |
| Data Privacy (Sec. 822) | 2 years after enactment |
| NRC Streamlined Licensing (Sec. 532) | 3 years after enactment (rulemaking deadline) |

---

## Appendix A: Comparison to Telecommunications Deregulation

The closest historical analogy is the breakup of AT&T (1984) and the Telecommunications Act of 1996:

| Telecom Transition | Energy Transition under this Act |
|-------------------|----------------------------------|
| AT&T monopoly dismantled into Baby Bells + competitive long distance | Utility monopoly separated into Infrastructure Co + Market Co + competitive Generation Co (Sec. 211) |
| Forced unbundling of local loops | Forced unbundling of distribution infrastructure (Sec. 211(a)(1)) |
| Universal Service Fund (47 U.S.C. Sec. 254) | Universal Energy Service Fund (Sec. 135) |
| FCC as market referee | FERC as market referee (Sec. 114) |
| TCP/IP as common protocol | Common Interoperability Protocol (Sec. 123) |
| Internet emerges from open architecture | Distributed energy mesh emerges from open architecture ([System Architecture](../concept/architecture.md)) |
| Telecom Act Section 251 interconnection obligations | Right to Interconnect (Sec. 113) |
| Number portability | Data portability (Sec. 822(f)) |

**Lessons Learned from Telecom Deregulation.** This Act addresses known failure modes of telecom deregulation:

1. **Regulatory Capture.** The telecom incumbents captured state PUCs and delayed meaningful competition for a decade. This Act addresses capture through revolving door restrictions (Sec. 735), transparency requirements (Sec. 736), automatic sunset of regulations (Sec. 737), independent funding of the EPSB (Sec. 123(b)(5)), and the Public Energy Advocate (Sec. 833).

2. **Incumbent Self-Dealing.** Bell companies used their infrastructure monopoly to favor their own services. This Act prohibits interlocking directorates (Sec. 853) and imposes a 10-year acquisition moratorium (Sec. 852).

3. **Hollow Universal Service.** The telecom USF was plagued by waste and fraud. The UESF includes annual audits (Sec. 135(d)), a sunset clause (Sec. 135(e)), and transparent disbursement.

The telecom transition took approximately 15 years from the AT&T breakup to broadband ubiquity. The energy transition has similar timeline potential if this legal framework is enacted decisively.

---

## Appendix B: Constitutional Analysis

### B.1 Commerce Clause Authority

Federal authority over the energy mesh rests on the Commerce Clause (Art. I, Sec. 8, cl. 3), consistent with existing FERC jurisdiction over interstate electricity markets under the Federal Power Act (16 U.S.C. Sec. 824 et seq.). The expansion to cover Local Energy Markets is justified by:

1. The interconnected nature of the Macro-Mesh, in which local market transactions affect interstate power flows through Converter Nodes;
2. The need for uniform technical standards — a patchwork of state protocols would balkanize the mesh, as the Supreme Court recognized in the analogous context of the dormant Commerce Clause in *Philadelphia v. New Jersey*, 437 U.S. 617 (1978);
3. Precedent from telecommunications regulation, in which the Telecommunications Act of 1996 was upheld as a valid exercise of Commerce Clause authority; and
4. The substantial effect on interstate commerce of local energy generation, storage, and trading activities considered in the aggregate, under *Gonzales v. Raich*, 545 U.S. 1 (2005).

### B.2 Takings Clause

Utility restructuring and stranded asset recovery must comply with the Takings Clause of the Fifth Amendment:

1. Functional separation under Sec. 211 is a regulation, not a taking — utilities retain ownership of their assets and are restructured into successor entities, each retaining a portion of the asset base.
2. Stranded asset recovery provisions (Sec. 221) ensure utilities receive a return OF prudent investments, satisfying the "just compensation" requirement.
3. The 15-year transition timeline (Sec. 221(a)) provides an adequate adjustment period.
4. Precedent: Telecom deregulation (*Verizon v. FCC*, 535 U.S. 467 (2002)) and airline deregulation survived takings challenges because the regulatory framework provided a reasonable transition.

### B.3 Preemption

Federal preemption of state laws under this Act is narrowly tailored to:

1. Interconnection rights (Sec. 113) — preventing state-level obstruction;
2. Technical standards (Sec. 123) — ensuring interoperability;
3. Generation rights (Sec. 112) — preventing prohibition of distributed generation; and
4. Anti-discrimination (Sec. 111(a)(2)) — ensuring non-discriminatory access.

States retain authority over:

1. Utility restructuring implementation details (within the Sec. 211 framework);
2. Consumer protection above federal minimums;
3. Permitting processes (within federal timelines);
4. Local market rules (within federal fairness requirements); and
5. Environmental and land-use regulation not inconsistent with this Act.

### B.4 Non-Delegation

This Act delegates technical standard-setting to the EPSB (Sec. 123), which is a non-governmental body. This delegation is constitutional because: (1) Congress has provided an intelligible principle — open, non-proprietary, interoperable standards for Grid-Connected Devices; (2) FERC retains approval authority over the CIP; (3) the EPSB is structured similarly to the Financial Accounting Standards Board (FASB), whose standards are incorporated by reference into SEC regulations and have been upheld; and (4) the automatic sunset provision (Sec. 737) ensures ongoing Congressional oversight.

---

## Appendix C: Legislative Roadmap

### Phase 1: Foundation (119th or 120th Congress)

1. **Energy Commons Act** (Title 1) — establishes rights, restructures FERC
2. **Federal Microgrid and Mesh Standards Act** (Title 2) — certification, Converter Node standards, CIP mandate
3. **Microgrid Investment Tax Credit** (Sec. 611) — immediate incentive for deployment
4. **Severability and General Provisions** (Titles 21-24) — structural provisions

### Phase 2: Markets and Transition (next Congressional session)

5. **Federal Energy Market Reform Act** (Title 3) — Local Energy Market framework, anti-manipulation, consumer protection, UESF
6. **Model State Enabling Act and Model State Transition Act** (Titles 4-5) — published for state adoption
7. **Grid Cybersecurity Act** (Title 9) — security standards, incident response
8. **Antitrust Provisions** (Title 19) — market structure protections
9. **Enforcement and Judicial Review** (Titles 14-16) — enforcement mechanisms

### Phase 3: Acceleration (following Congressional session)

10. **Microgrid Deployment Fund** (Sec. 612) — appropriation
11. **Federal permitting reform and NEPA provisions** (Title 17) — environmental compliance
12. **Environmental Justice provisions** (Title 18) — equity requirements
13. **Nuclear Regulatory Provisions** (Title 10) — NRC streamlined licensing
14. **Rural and Tribal Microgrid Initiative** (Sec. 612(b))
15. **Interstate Compact Authorization** (Title 20)

### Ongoing

- EPSB protocol development (years 1-3, then continuous updates)
- State adoption of Model Enabling Act and Transition Act
- Pilot program deployment and evaluation
- Workforce transition program operation
- Programmatic EIS completion (2 years from enactment)
- NRC streamlined licensing rulemaking (3 years from enactment)

---

## Appendix D: Model Regulatory Forms

*To be developed by FERC within 1 year of enactment:*

1. **Form MG-1**: Tier 1 Microgrid Self-Certification (target: 2-page form)
2. **Form MG-2**: Tier 2 Microgrid Certification Application
3. **Form MG-3**: Tier 3 Microgrid Certification Application
4. **Form CN-1**: Converter Node Operator Certification Application
5. **Form IC-1**: Interconnection Application (target: 1-page form for Tier 1)
6. **Form IC-2**: Interconnection Complaint to Federal Ombudsman
7. **Form LEM-1**: Local Energy Market Registration
8. **Form WB-1**: Whistleblower Complaint

---

## Appendix E: Cross-Reference to System Architecture

This Act provides the legal framework for the technical architecture described in the [System Architecture](../concept/architecture.md). The following cross-references map architectural layers to legal provisions:

| Architecture Layer | Architecture Document Section | Legal Provisions |
|-------------------|------------------------------|-----------------|
| Layer 1: Generation | Generation — Hyperlocal + Meshed | Right to Generate (Sec. 112), Microgrid Certification (Sec. 121), Tax Incentives (Sec. 611) |
| Layer 2: Distribution | DC Microgrids Federated into a Macro-Mesh | Right to Interconnect (Sec. 113), Converter Node Standards (Sec. 122), CIP (Sec. 123), Property/Land Use (Sec. 214) |
| Layer 3: Storage | Distributed and Layered by Time Horizon | Microgrid Certification storage requirements (Sec. 121), Insurance (Sec. 413), NEPA categorical exclusion for storage <10MWh (Sec. 711a) |
| Layer 4: Control | Market-Based, Autonomous, Software-Defined | Local Energy Markets (Sec. 131), Inter-Microgrid Markets (Sec. 132), Consumer Protection (Sec. 134), CIP (Sec. 123) |
| Layer 5: Economics | Energy as a Protocol | Utility Restructuring (Sec. 211), Stranded Assets (Sec. 221), Anti-Monopoly (Sec. 132(c)), Antitrust (Title 19) |
| Blockers: Regulatory Capture | Why This Doesn't Exist Yet | Anti-Capture (Title 13), Revolving Door (Sec. 735), Transparency (Sec. 736) |
| Blockers: Interconnection | Why This Doesn't Exist Yet | Right to Interconnect (Sec. 113), Federal Ombudsman (Sec. 113(d)), Deemed Approved (Sec. 113(c)) |
| Blockers: Standards | Why This Doesn't Exist Yet | CIP (Sec. 123), EPSB (Sec. 123(b)) |

---

*This framework is a living document. It should evolve as technology advances, pilots produce data, and stakeholder input refines the approach. All section numbers and cross-references should be verified by legislative counsel before introduction.*

See: [System Architecture](../concept/architecture.md)
