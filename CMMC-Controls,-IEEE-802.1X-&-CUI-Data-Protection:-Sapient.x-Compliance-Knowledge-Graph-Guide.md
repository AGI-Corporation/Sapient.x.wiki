# CMMC Controls, IEEE 802.1X & CUI Data Protection: Sapient.x Compliance Knowledge Graph Guide

> Last updated: March 2026 | Maintained by AGI Corporation

This guide documents how `Sapient.x` serves as the **compliance intelligence backbone** for AGI Corporation — storing, querying, and reasoning across CMMC controls, IEEE 802.1X network access events, CUI data flows, and the full Cybersecurity Domains framework via its Neo4j knowledge graph.

---

## Cybersecurity Domains Ontology in Sapient.x

Sapient.x models the entire Cybersecurity Domains framework as a **queryable graph ontology**:

```cypher
// Core domain nodes
(:CybersecurityDomain {name: "Security Architecture"})
(:CybersecurityDomain {name: "Risk Assessment"})
(:CybersecurityDomain {name: "Governance"})
(:CybersecurityDomain {name: "Threat Intelligence"})
(:CybersecurityDomain {name: "Security Operation"})
(:CybersecurityDomain {name: "User Education"})
(:CybersecurityDomain {name: "Framework and Standard"})
(:CybersecurityDomain {name: "Physical Security"})
(:CybersecurityDomain {name: "Career Development"})

// Sub-domain relationships
(:CybersecurityDomain {name: "Security Architecture"})
  -[:HAS_SUBDOMAIN]->()
  {name: "Security Engineering", "Cryptography", "Access Control",
   "Cloud Security", "Network Design", "Federated Identity",
   "Identity & Access Management", "Privileged Access Management"}

// Control-to-domain mappings
(:NISControl {id: "3.5.3", name: "MFA"})
  -[:MAPS_TO]->(:CybersecurityDomain {name: "Security Architecture"})
  -[:SATISFIES]->(:CMMCControl {id: "IA.3.083"})
```

---

## CMMC Controls Knowledge Graph

### CMMC Control Node Schema

```yaml
cmmc_control_node:
  properties:
    control_id: "AC.2.006"        # CMMC control identifier
    domain: "Access Control"       # CMMC domain
    practice_level: 2              # CMMC Level (1, 2, or 3)
    nist_mapping: "3.1.1"         # NIST SP 800-171 mapping
    description: "Limit system access to authorized users"
    implementation_status: "compliant"  # or: partial, non_compliant
    last_assessed: "2026-03-01"
    agent_responsible: "guardrails-"
    evidence_nodes: ["AuditLog:2026-03", "PolicyRecord:AC-001"]
```

### CMMC Controls Summary by Domain

| CMMC Domain | Key Controls in Graph | guardrails- Coverage |
|---|---|---|
| Access Control (AC) | AC.1.001, AC.2.005, AC.2.006, AC.3.017 | IAM enforcement, BMFA |
| Audit & Accountability (AU) | AU.2.041, AU.2.042, AU.3.045 | Immutable audit trail |
| Config Management (CM) | CM.2.061, CM.2.062, CM.3.068 | Epoch commit logging |
| Identification & Auth (IA) | IA.3.083, IA.3.084 | BMFA, MFA enforcement |
| Incident Response (IR) | IR.2.092, IR.2.093 | SIEM, breach notification |
| Risk Assessment (RA) | RA.2.141, RA.2.142 | Vuln scan integration |
| System & Comms (SC) | SC.3.177, SC.3.187 | TLS 1.3, AES-256-GCM |
| System Integrity (SI) | SI.1.210, SI.2.214, SI.2.216 | Code scan, patch mgmt |

### Compliance Gap Query

```cypher
// Find all non-compliant CMMC controls and responsible agents
MATCH (control:CMMCControl {implementation_status: "non_compliant"})
MATCH (control)-[:AGENT_RESPONSIBLE]->(agent:Agent)
MATCH (control)-[:IN_DOMAIN]->(domain:CMMCDomain)
RETURN domain.name, control.control_id, control.description,
       agent.id, control.last_assessed
ORDER BY domain.name, control.control_id
```

---

## IEEE 802.1X Network Access Control Integration

### 802.1X Node Schema in Sapient.x

IEEE 802.1X authentication events are ingested into Sapient.x as **network access nodes**:

```python
from sapient_x.ingestion import NetworkAccessIngester

ingester = NetworkAccessIngester(source="ieee_802_1x")

@ingester.on_event("authentication_attempt")
def ingest_802_1x_event(event: dict):
    graph.merge(
        node_type="NetworkAccessEvent",
        properties={
            "event_id": event["id"],
            "device_mac": event["device_mac"],
            "username": event["username"],
            "auth_method": event["eap_method"],  # EAP-TLS, EAP-TTLS
            "result": event["result"],           # SUCCESS, FAILURE, QUARANTINE
            "vlan_assigned": event["vlan"],
            "timestamp": event["timestamp"],
            "radius_server": event["radius_server"]
        }
    )
    # Link to Agent node if device is an AGI Corp agent
    if event.get("agent_id"):
        graph.create_edge(
            from_node=("Agent", {"id": event["agent_id"]}),
            to_node=("NetworkAccessEvent", {"event_id": event["id"]}),
            edge_type="AUTHENTICATED_VIA"
        )
```

### How IEEE 802.1X Enhances Sapient.x Security

| 802.1X Capability | Sapient.x Integration | Compliance Benefit |
|---|---|---|
| Port-level authentication | All agent nodes require 802.1X before graph write access | NIST 800-171 §3.1.1 |
| Dynamic VLAN assignment | Agent VLANs tracked in graph; CUI agents isolated to restricted VLAN | CMMC AC.2.006 |
| EAP-TLS certificate auth | Certificate fingerprints stored as agent identity nodes | NIST 800-171 §3.5.3 |
| Quarantine non-compliant | Non-compliant devices quarantined; Sapient.x blocks their graph writes | CMMC SI.2.214 |
| RADIUS audit logs | All 802.1X events ingested to Sapient.x for cross-correlation | CMMC AU.2.041 |
| Guest VLAN isolation | Guest agents restricted to public graph namespace | CMMC AC.3.017 |

### 802.1X + BMFA Combined Authentication Flow

```
Agent Connection Request
        ↓
[IEEE 802.1X Port Authentication]
        ↓
[RADIUS: EAP-TLS Certificate Validation]
        ↓
[BMFA: Blockchain Signature Verification]
        ↓
[Sapient.x: Agent Identity + Compliance Check]
  ├─ Non-compliant → VLAN_QUARANTINE
  ├─ Compliant + CUI scope → VLAN_CUI_RESTRICTED
  └─ Fully verified → VLAN_PRODUCTION
        ↓
[Graph Access Granted with Scoped Permissions]
```

---

## CUI Data Flow Mapping

Sapient.x auto-generates **Data-Flow Maps** for CUI as required by CMMC and DFARS:

```python
from sapient_x.compliance import CUIDataFlowMapper

mapper = CUIDataFlowMapper()

# Generate Data-Flow Map for all CUI across AGI Corp ecosystem
data_flow_report = mapper.generate(
    include_repos=["guardrails-", "evolution-agent", "Sapient.x", "Route.X"],
    sensitivity_filter=["CUI", "CUI_EXPORT_CONTROLLED"],
    output_format=["graph_visualization", "dfars_report", "cmmc_evidence"]
)

# Cypher query to trace CUI flow
# MATCH p = (source:DataSource {sensitivity: 'CUI'})-[:DATA_FLOWS_TO*1..5]->(sink:DataSink)
# RETURN p, nodes(p), relationships(p)
```

### CUI Encryption Coverage Tracked in Graph

```cypher
// Verify all CUI data nodes have encryption coverage
MATCH (data:CUIRecord)
WHERE data.encryption_at_rest IS NULL OR data.encryption_at_rest = false
RETURN data.id, data.classification, data.storage_location
  AS unencrypted_cui_violations
// Expected result: empty (zero violations)
```

---

## Security Operation Domain Integration

Sapient.x feeds the **Security Operation** domain (SIEM, SOC, Incident Response, Vulnerability Management):

```yaml
security_operation_integration:
  siem:
    push_events_to: [splunk, qradar, sentinel]
    event_types:
      - network_access_anomaly     # 802.1X failures above threshold
      - cui_access_unauthorized    # CUI access by non-authorized agent
      - compliance_gap_detected    # New CMMC non-compliance found
      - bmfa_failure               # Blockchain auth failure
    
  vulnerability_management:
    ingest_scan_results: true
    correlate_with_agent_graph: true  # Which agents are exposed?
    auto_create_remediation_tasks: true
    sla_tracking:
      CRITICAL: 24h
      HIGH: 7d
      MEDIUM: 30d
      
  incident_response:
    auto_isolate_compromised_agent: true  # Remove from graph, quarantine VLAN
    preserve_graph_snapshot: true         # Chain-of-custody for forensics
    breach_notification_trigger: "cui_exfiltration_detected"
```

---

## Threat Intelligence Domain Integration

Sapient.x ingests IOCs (Indicators of Compromise) and enriches agent context:

```python
from sapient_x.threat_intel import ThreatFeedIngester

ingester = ThreatFeedIngester(
    feeds=[
        {"source": "MITRE_ATT&CK", "type": "external"},
        {"source": "ISAC_feeds", "type": "industry_specific"},
        {"source": "internal_redteam", "type": "internal"},
        {"source": "guardrails_violations", "type": "contextual"}
    ]
)

# IOC nodes linked to agent nodes that match
# (:IOC {type: 'ip', value: '...'})-[:ASSOCIATED_WITH]->(:Agent)
# Enables: Which of our agents have been seen communicating with known bad IPs?
```

---

## Framework & Standards Mapping

| Framework | Sapient.x Graph Coverage |
|---|---|
| **NIST SP 800-171** | All 110 controls mapped as graph nodes with compliance status |
| **CMMC Level 2** | 110 practices stored with evidence links and agent assignments |
| **IEEE 802.1X** | Network access events as graph nodes; EAP method, VLAN, result |
| **DFARS 252.204-7012** | CUI data flow map auto-generated; breach events linked to DC3 reports |
| **ISO/IEC 27001** | Annex A controls mapped to agent responsibilities |
| **COBIT** | APO/DSS processes linked to governance and compliance nodes |
| **SANS/CSC** | CIS Critical Controls mapped to security domain nodes |

---

## Related Wiki Pages

- [Sapient.x: Spatial Intelligence Guide](https://github.com/AGI-Corporation/Sapient.x/wiki/Sapient.x:-Spatial-Intelligence-&-Cross%E2%80%90Repo-Integration-Guide)
- [Guardrails: BMFA & CUI Compliance Guide](https://github.com/AGI-Corporation/guardrails-/wiki)
- [Evolution-Agent: Epoch Lifecycle Guide](https://github.com/AGI-Corporation/evolution-agent/wiki/Evolution%E2%80%90Agent:-Epoch-Lifecycle-&-Cross%E2%80%90Repo-Integration-Guide)

## Related Discussions

- [Sapient.x Graph Federation](https://github.com/AGI-Corporation/Sapient.x/discussions/25)
- [Spatial Graph Architecture](https://github.com/AGI-Corporation/Sapient.x/discussions)
