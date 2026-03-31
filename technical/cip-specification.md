# Common Interoperability Protocol (CIP) — Technical Specification

## Overview

The Common Interoperability Protocol (CIP) is the universal communication standard for all devices in the federated energy mesh. It is to the energy mesh what TCP/IP is to the internet: the protocol that enables any device from any manufacturer to participate in any microgrid or market.

This document defines the protocol architecture, message formats, security model, and compliance requirements. It is structured as a technical specification suitable for implementation by device manufacturers, microgrid operators, and market system developers.

**Design philosophy**: Simple enough for a $50 smart plug to implement. Powerful enough to coordinate a 50MW district microgrid. Extensible enough to accommodate technologies that don't exist yet.

---

## 1. Protocol Architecture

### 1.1 Layer Model

CIP follows a layered architecture mapped to the OSI model:

```
┌─────────────────────────────────────────┐
│  Layer 7: Application                    │
│  Market bidding, dispatch, settlement,   │
│  device management, firmware updates     │
├─────────────────────────────────────────┤
│  Layer 6: Presentation                   │
│  CIP message encoding (CBOR/JSON),      │
│  compression, schema validation          │
├─────────────────────────────────────────┤
│  Layer 5: Session                        │
│  Device authentication, session mgmt,    │
│  capability negotiation                  │
├─────────────────────────────────────────┤
│  Layer 4: Transport                      │
│  MQTT 5.0 (primary), CoAP (constrained),│
│  WebSocket (browser/UI)                  │
├─────────────────────────────────────────┤
│  Layer 3: Network                        │
│  IPv6 (mandatory), 6LoWPAN (constrained)|
├─────────────────────────────────────────┤
│  Layer 2: Data Link                      │
│  Ethernet, Wi-Fi, Thread, LoRaWAN,      │
│  PLC (power line communication)          │
├─────────────────────────────────────────┤
│  Layer 1: Physical                       │
│  (Transport-agnostic — any physical     │
│  medium that supports IPv6)              │
└─────────────────────────────────────────┘
```

### 1.2 Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Network layer | IPv6 mandatory | Sufficient address space for billions of devices. No NAT required. Stateless autoconfiguration (SLAAC) for zero-config deployment. |
| Primary transport | MQTT 5.0 | Pub/sub model matches the market architecture (devices subscribe to price signals, publish bids). QoS levels 0/1/2 for different reliability requirements. Widely implemented. Low overhead. |
| Constrained transport | CoAP (RFC 7252) | For devices with <64KB RAM (smart plugs, sensors). UDP-based, low overhead, maps cleanly to MQTT topics. |
| Encoding | CBOR (RFC 8949) primary, JSON fallback | CBOR is binary, compact, and schema-compatible with JSON. Constrained devices use CBOR. UIs and debugging tools use JSON. Both are first-class citizens. |
| Security | TLS 1.3 (MQTT), DTLS 1.3 (CoAP), COSE (message-level) | Transport encryption + message-level signatures. Defense in depth. |
| Identity | X.509 certificates with EPSB root CA | Every device has a unique identity. Manufacturer certificates chain to EPSB root. Revocation via OCSP stapling. |

### 1.3 Topic Namespace

CIP uses a hierarchical MQTT topic structure:

```
cip/v1/{region}/{microgrid}/{device_type}/{device_id}/{message_type}
```

Examples:
```
cip/v1/pjm-east/mg-arlington-heights/battery/bat-001/bid
cip/v1/pjm-east/mg-arlington-heights/solar/sol-042/telemetry
cip/v1/pjm-east/mg-arlington-heights/market/clearing
cip/v1/pjm-east/converter/cn-005/routing
cip/v1/pjm-east/coordinator/emergency
```

**Wildcard subscriptions** enable efficient aggregation:
- Market operator subscribes to `cip/v1/pjm-east/mg-arlington-heights/+/+/bid` to receive all bids
- Regional coordinator subscribes to `cip/v1/pjm-east/+/market/clearing` to monitor all market clearings
- Device owner subscribes to `cip/v1/pjm-east/mg-arlington-heights/+/{device_id}/#` to monitor their devices

---

## 2. Device Profiles

Every CIP device implements one or more **profiles** that define its capabilities and required message types.

### 2.1 Profile Registry

| Profile | Description | Required Messages | Typical Devices |
|---------|-------------|-------------------|-----------------|
| `generator` | Produces electrical energy | telemetry, bid, dispatch_ack, capability | Solar PV, wind, SMR, CHP, fuel cell |
| `storage` | Stores and releases energy | telemetry, bid, dispatch_ack, capability, soc_report | Battery, supercapacitor, flywheel |
| `load` | Consumes electrical energy | telemetry, bid, capability | HVAC, water heater, EV charger, lighting |
| `load_fixed` | Non-dispatchable load | telemetry, capability | Refrigerator, medical equipment, servers |
| `converter` | Converts between voltage levels or AC/DC | telemetry, routing, fault_report, capability | Converter nodes, building AC-DC converters |
| `meter` | Measures energy flow | telemetry, settlement_data | Revenue meters, submeters |
| `controller` | Manages a microgrid or subsystem | market_clearing, dispatch, emergency, capability | Microgrid controllers, building EMS |
| `market` | Operates an energy market | market_clearing, price_signal, settlement | Market clearing engines |
| `legacy_adapter` | Wraps a non-CIP device | telemetry, bid, capability | AC appliance with CIP adapter dongle |

### 2.2 Capability Advertisement

On connection, every device publishes a `capability` message to its topic:

```json
{
  "cip_version": "1.0",
  "device_id": "bat-001",
  "profiles": ["storage"],
  "manufacturer": "ExampleCorp",
  "model": "PowerWall-DC",
  "firmware": "2.3.1",
  "capabilities": {
    "max_charge_kw": 10.0,
    "max_discharge_kw": 10.0,
    "capacity_kwh": 20.0,
    "voltage_nominal_v": 380,
    "voltage_range_v": [361, 399],
    "bidirectional": true,
    "grid_forming": false,
    "dispatchable": true,
    "ramp_rate_kw_per_sec": 5.0
  },
  "security": {
    "cert_fingerprint": "sha256:ab12cd34...",
    "supported_ciphers": ["TLS_AES_256_GCM_SHA384"]
  },
  "timestamp": "2026-03-29T14:30:00Z"
}
```

This enables **automatic discovery**: a microgrid controller can discover all connected devices and their capabilities without manual configuration.

---

## 3. Core Message Types

### 3.1 Telemetry

Published by all devices at regular intervals (configurable, default 1 second for generators/storage, 5 seconds for loads, 100ms for converter nodes).

```json
{
  "type": "telemetry",
  "device_id": "sol-042",
  "timestamp": "2026-03-29T14:30:01.234Z",
  "measurements": {
    "power_kw": 8.7,
    "voltage_v": 384.2,
    "current_a": 22.6,
    "energy_kwh_cumulative": 12847.3,
    "temperature_c": 42.1
  },
  "status": "operating",
  "alerts": []
}
```

### 3.2 Market Bid

Published by dispatchable devices when a market clearing cycle opens.

```json
{
  "type": "bid",
  "device_id": "bat-001",
  "market_interval": "2026-03-29T14:30:00Z/PT5M",
  "offers": [
    {
      "direction": "sell",
      "quantity_kwh": 2.5,
      "price_per_kwh": 0.12,
      "constraints": {
        "min_soc_after": 0.20,
        "max_cycles_today": 2
      }
    },
    {
      "direction": "buy",
      "quantity_kwh": 5.0,
      "price_per_kwh": 0.05,
      "constraints": {
        "max_soc_after": 0.95
      }
    }
  ],
  "signature": "base64:..."
}
```

**Bid structure**: Bids are price-quantity pairs with optional constraints. The market clearing engine optimizes across all bids subject to constraints and network capacity. Residential devices can set permanent price ceilings and floors (Legal Framework Sec. 134) — the device agent enforces these automatically.

### 3.3 Market Clearing

Published by the market operator after each clearing cycle.

```json
{
  "type": "market_clearing",
  "microgrid_id": "mg-arlington-heights",
  "interval": "2026-03-29T14:30:00Z/PT5M",
  "clearing_price_per_kwh": 0.085,
  "total_supply_kwh": 145.2,
  "total_demand_kwh": 142.8,
  "surplus_kwh": 2.4,
  "dispatches": [
    {
      "device_id": "bat-001",
      "action": "discharge",
      "quantity_kwh": 2.5,
      "price_per_kwh": 0.085
    },
    {
      "device_id": "load-hvac-017",
      "action": "consume",
      "quantity_kwh": 3.2,
      "price_per_kwh": 0.085
    }
  ],
  "export_to": [
    {
      "converter_node": "cn-005",
      "quantity_kwh": 2.4,
      "price_per_kwh": 0.078
    }
  ],
  "signature": "base64:..."
}
```

### 3.4 Fault Report

Published by any device that detects a fault condition. Priority: QoS 2 (exactly once delivery).

```json
{
  "type": "fault_report",
  "device_id": "cn-005",
  "timestamp": "2026-03-29T14:30:01.002Z",
  "fault_type": "overcurrent",
  "severity": "critical",
  "measurements": {
    "current_a": 1250.0,
    "voltage_v": 12.3,
    "fault_impedance_ohm": 0.01
  },
  "action_taken": "circuit_isolated",
  "isolation_time_ms": 0.8,
  "affected_segments": ["mg-arlington-heights-bus-3"],
  "signature": "base64:..."
}
```

### 3.5 Dispatch Command

Sent by a microgrid controller to a specific device. Used only when distributed market clearing is insufficient (emergency, communication degradation, non-convex optimization).

```json
{
  "type": "dispatch",
  "source": "controller-mg-arlington-heights",
  "target": "bat-001",
  "timestamp": "2026-03-29T14:30:00Z",
  "command": "discharge",
  "parameters": {
    "power_kw": 10.0,
    "duration_minutes": 30,
    "priority": "emergency"
  },
  "authority": "ieee2030.7_tertiary",
  "signature": "base64:..."
}
```

Devices **must** comply with dispatch commands from their authorized controller (IEEE 2030.7 tertiary control). If a dispatch would violate a device's physical constraints (e.g., discharge below minimum SOC), the device responds with `dispatch_nak` explaining the constraint.

### 3.6 Emergency Broadcast

Sent by regional coordinators or microgrid controllers during emergency conditions. All devices must process emergency messages immediately.

```json
{
  "type": "emergency",
  "source": "coordinator-pjm-east",
  "scope": "region",
  "timestamp": "2026-03-29T14:30:00Z",
  "emergency_type": "cyber_intrusion",
  "directive": "island_all",
  "affected_microgrids": ["mg-arlington-heights", "mg-clarendon"],
  "duration_minutes": 1440,
  "authority": "ferc_emergency_order_2026-0042",
  "signature": "base64:..."
}
```

---

## 4. Security Model

### 4.1 Identity and Authentication

- Every CIP device has a **unique X.509 certificate** issued by a manufacturer certificate authority (CA) that chains to the **EPSB root CA**
- Device identity is bound to the certificate — no shared secrets, no default passwords
- Manufacturer CAs are audited annually by EPSB (modeled on the Web PKI CA/Browser Forum audit requirements)
- **Device enrollment**: When a device first connects to a microgrid, it presents its certificate. The microgrid controller verifies the chain and registers the device. No manual configuration needed.
- **Revocation**: Via OCSP stapling (RFC 6066). Compromised devices can be revoked in real-time by the manufacturer CA or the EPSB root.

### 4.2 Transport Security

| Transport | Security | Cipher Suite |
|-----------|----------|-------------|
| MQTT | TLS 1.3 | TLS_AES_256_GCM_SHA384 (mandatory), TLS_CHACHA20_POLY1305_SHA256 (optional) |
| CoAP | DTLS 1.3 | Same cipher suites adapted for UDP |
| WebSocket | WSS (TLS 1.3) | Same cipher suites |

- **Mutual TLS (mTLS)**: Both client and server authenticate. No anonymous connections.
- **Perfect forward secrecy**: Mandatory via ephemeral Diffie-Hellman key exchange.
- **Certificate pinning**: Devices pin the EPSB root CA and their microgrid controller's certificate.

### 4.3 Message-Level Security

Critical messages (bids, dispatch commands, market clearings, fault reports, emergency broadcasts) include a **COSE signature** (RFC 9052):

- Signed by the sending device's private key
- Verifiable by any recipient using the sender's certificate
- Provides non-repudiation (the sender cannot deny sending the message)
- Prevents tampering even if transport security is compromised

### 4.4 Authorization

Role-based access control (RBAC) enforced by the MQTT broker/CoAP server:

| Role | Permissions |
|------|------------|
| `device` | Publish to own topics. Subscribe to market clearing, price signals, dispatch commands for own microgrid. |
| `controller` | All device permissions + publish dispatch commands + subscribe to all device telemetry in own microgrid. |
| `market_operator` | Publish market clearing. Subscribe to all bids in own microgrid. |
| `regional_coordinator` | Publish emergency broadcasts. Subscribe to all market clearings in own region. |
| `device_owner` | Subscribe to telemetry and settlement data for own devices. Configure device parameters. |
| `auditor` | Read-only access to all market and settlement data in a region (for regulatory compliance). |

### 4.5 Cybersecurity Incident Response

Per Legal Framework Sec. 512:

1. Device detects anomaly (unexpected command, certificate mismatch, unusual traffic pattern)
2. Device publishes `security_alert` message to its controller
3. Controller evaluates and may escalate to regional cybersecurity coordinator
4. If confirmed intrusion: microgrid islands automatically (default-safe)
5. Incident reported to CISA per Legal Framework timelines (24h critical, 72h standard)
6. Compromised device certificates revoked via OCSP

---

## 5. Market Protocol

### 5.1 Market Clearing Cycle

```
T+0.0s   Market operator publishes price_signal (previous clearing price + forecast)
T+0.0s   Devices begin computing bids based on current state + price signal
T+0.5s   Bid submission window opens
T+2.0s   Bid submission window closes
T+2.0s   Market operator runs clearing algorithm (ADMM or equivalent)
T+2.5s   Market operator publishes market_clearing with dispatch instructions
T+2.5s   Devices execute dispatches
T+5.0m   Settlement data recorded
         Cycle repeats
```

**Timing**: The full cycle completes in <3 seconds of computation. The 5-minute market interval is set by the Legal Framework as the maximum; the protocol supports sub-minute intervals as infrastructure matures.

### 5.2 Inter-Microgrid Trading

When a microgrid has surplus or deficit after local clearing, it trades through converter nodes:

```
[Microgrid A: surplus 10kWh @ $0.06/kWh]
         ↓ export offer via converter node
[Converter Node: publishes available capacity and fee ($0.005/kWh)]
         ↓
[Microgrid B: deficit 8kWh, willing to pay up to $0.10/kWh]
         → accepts 8kWh @ $0.065/kWh (A's price + CN fee)
         → remaining 2kWh offered to next adjacent microgrid
```

This is implemented as a second-tier market that clears after local markets:

1. Local markets clear (intra-microgrid)
2. Surplus/deficit signals propagate to converter nodes
3. Inter-microgrid market clears across connected microgrids
4. Settlement recorded at both microgrid and converter node levels

### 5.3 Settlement and Metering

- All energy flows are metered at the device level (CIP telemetry) and at the converter node level (revenue-grade metering per ANSI C12.20)
- Settlement occurs daily, reconciling:
  - Intra-microgrid transactions (device-to-device within a microgrid)
  - Inter-microgrid transactions (through converter nodes)
  - Default service consumption (backstop rate)
  - Grid services provided (frequency regulation, voltage support)
- Settlement data is published to participants and available to auditors
- Disputes are resolved first by the Market Company, then by the Regional Mesh Coordinator, then by FERC (Legal Framework Sec. 811)

---

## 6. Constrained Device Support

Many CIP devices (smart plugs, sensors, simple loads) have limited processing power and memory (<64KB RAM, <256KB flash).

### 6.1 CIP-Lite Profile

Constrained devices implement **CIP-Lite**, a minimal subset:

| Feature | CIP Full | CIP-Lite |
|---------|----------|----------|
| Transport | MQTT 5.0 | CoAP |
| Encoding | CBOR or JSON | CBOR only |
| Security | TLS 1.3 + COSE | DTLS 1.3 + COSE (simplified key schedule) |
| Messages | All | Telemetry, capability, bid (simplified), dispatch_ack |
| Market participation | Direct bidding | Delegated to gateway/controller |
| Firmware updates | Direct OTA | Via gateway |

### 6.2 Gateway Architecture

Constrained devices connect through a **CIP gateway** (typically the microgrid controller or a dedicated hub):

```
[Smart Plug] ←CoAP/DTLS→ [CIP Gateway] ←MQTT/TLS→ [Microgrid Controller]
[Sensor]     ←CoAP/DTLS→ [CIP Gateway]
[Legacy AC]  ←Local→      [CIP Adapter] ←CoAP/DTLS→ [CIP Gateway]
```

The gateway translates CIP-Lite messages to full CIP and acts as the device's market agent (bidding on its behalf based on owner-configured preferences).

---

## 7. Legacy Device Integration

### 7.1 CIP Adapter

Non-CIP devices (existing AC appliances, older solar inverters, legacy battery systems) connect through a **CIP adapter**:

- Physical: Plugs in between the device and its power connection (inline adapter) or connects to the device's communication port (serial/Modbus/SunSpec adapter)
- Function: Monitors power consumption/generation, reports telemetry, accepts dispatch commands (for controllable devices like smart thermostats with dry contact relays)
- Market participation: The adapter bids on behalf of the legacy device based on its consumption pattern and owner preferences
- Cost target: $25–50 retail for inline power adapters, $100–200 for protocol adapters

### 7.2 Backward Compatibility with Existing Standards

CIP is designed to coexist with and eventually replace existing energy communication standards:

| Existing Standard | CIP Integration Path |
|-------------------|---------------------|
| IEEE 2030.5 (SEP 2.0) | CIP gateway translates SEP 2.0 messages to CIP. SEP 2.0 devices are first-class participants via gateway. |
| OpenADR 2.0 | Demand response signals mapped to CIP dispatch commands. OpenADR VENs connect through CIP gateway. |
| SunSpec Modbus | CIP adapter reads SunSpec registers and publishes as CIP telemetry. Existing solar inverters work without firmware update. |
| IEC 61850 (GOOSE/MMS) | CIP-61850 bridge for substation equipment. Maps IEC 61850 data objects to CIP message types. |
| Modbus TCP/RTU | Generic Modbus-to-CIP adapter. Register mapping configured per device type. |
| BACnet (building automation) | CIP-BACnet gateway for HVAC and lighting systems. |

---

## 8. Versioning and Extension

### 8.1 Protocol Versioning

- CIP versions follow semantic versioning: `MAJOR.MINOR.PATCH`
- **Major** version changes (breaking): New major versions must be backward-compatible for 5 years (devices supporting v1 must work with v2 brokers and vice versa during the transition)
- **Minor** version changes (additive): New message types, new profile fields. Older devices ignore unknown fields (forward-compatible by design).
- **Patch** version changes: Bug fixes, clarifications. No behavioral changes.

### 8.2 Extension Mechanism

Manufacturers and operators can define **custom extensions** using a namespaced field:

```json
{
  "type": "telemetry",
  "device_id": "bat-001",
  "measurements": {
    "power_kw": 8.7,
    "voltage_v": 384.2
  },
  "ext": {
    "com.examplecorp.cell_balance": [3.65, 3.64, 3.66, 3.65],
    "com.examplecorp.thermal_runaway_risk": 0.001
  }
}
```

Extensions are:
- Namespaced by reverse domain (like Java packages) to prevent collision
- Ignored by devices that don't understand them (graceful degradation)
- Candidates for promotion to core CIP fields if widely adopted (EPSB reviews extensions annually)

---

## 9. Compliance and Certification

### 9.1 Compliance Levels

| Level | Requirements | Target Devices |
|-------|-------------|----------------|
| **CIP-Lite Certified** | Implements CIP-Lite profile, passes constrained device test suite | Smart plugs, sensors, simple loads |
| **CIP Basic Certified** | Implements at least one full profile, passes core test suite | Solar inverters, batteries, EV chargers |
| **CIP Market Certified** | CIP Basic + passes market participation test suite (bid/clearing/settlement) | Devices that participate in energy markets |
| **CIP Controller Certified** | CIP Market + passes microgrid controller test suite (IEEE 2030.7 compliance, dispatch, fault management) | Microgrid controllers, building EMS |
| **CIP Converter Certified** | CIP Controller + passes converter node test suite (routing, fault isolation, bidirectional metering) | Converter nodes |

### 9.2 Testing and Certification Process

1. Manufacturer submits device for testing at an EPSB-accredited testing lab (5 regional labs, per Implementation Playbook Phase 2)
2. Lab runs the applicable test suite (automated, takes 1–5 days depending on level)
3. Results submitted to EPSB
4. EPSB issues certificate (valid 3 years) and lists device in the public certified device registry
5. Manufacturers may self-certify for CIP-Lite level; all other levels require lab testing

### 9.3 Open-Source Reference Implementation

EPSB maintains an **open-source reference implementation** of the full CIP stack:

- **Language**: C (embedded/constrained), Rust (systems), Python (prototyping and testing)
- **License**: Apache 2.0 (permissive, allows commercial use without patent risk)
- **Components**: MQTT client library, CoAP client library, CBOR encoder/decoder, message validators, market bidding agent, test suite
- **Purpose**: Ensures any manufacturer can implement CIP without paying licensing fees or reverse-engineering the spec. Provides a reference for compliance testing.

---

## 10. Performance Requirements

| Metric | Requirement | Notes |
|--------|------------|-------|
| Telemetry latency (device to controller) | <100ms (p99) | Measured end-to-end including encoding, transport, decoding |
| Bid submission latency | <500ms (p99) | From price signal receipt to bid publication |
| Market clearing latency | <500ms | From bid window close to clearing publication |
| Fault report latency | <10ms (p99) | Critical safety path — hardwired backup required for <1ms |
| Emergency broadcast propagation | <1s (region-wide) | From coordinator to all devices in a region |
| Concurrent devices per broker | 100,000+ | Per microgrid MQTT broker instance |
| Message throughput per broker | 1M messages/second | Sustained, with QoS 0/1 mix |
| Device memory (CIP-Lite) | <32KB RAM, <128KB flash | For constrained device profile |
| Device memory (CIP Full) | <1MB RAM, <4MB flash | For full profile implementation |

---

*This specification is maintained by the Energy Protocol Standards Body (EPSB) under the governance framework defined in the Legal Framework, Sec. 123. All changes follow the EPSB's open process: public RFC → working group review → public comment → EPSB board approval. The open-source reference implementation is updated concurrently with specification changes.*

See: [System Architecture](../concept/architecture.md) | [Legal Framework](../legal/framework.md)
