# Cybersecurity Projects

## Python Validation Case Study

### [Structured Outputs Validation Pipeline](structured-outputs-pipeline/README.md)

A Python 3.12 pipeline with JSON Schema validation, one repair attempt, failure quarantine, and separate first-pass and recovered-quality metrics.

The committed results transcript records eight fixtures: two accepted immediately, five accepted after repair, and one rejected. The case study and results are available; executable source, schemas, and fixtures have not yet been published in this repository.

## Security Monitoring Labs

- [Security Onion Zeek ingestion troubleshooting](../labs/security-onion-zeek-ingestion/README.md) — completed investigation with Hunt evidence
- [Palo Alto threat investigation and control validation](../labs/palo-alto-threat-investigation/README.md) — triaged a simulated C2 alert and validated a custom PDF signature and selective domain blocking
- [Wazuh SIEM endpoint monitoring](../labs/wazuh-siem-deployment/README.md) — enrolled a Windows 11 endpoint and validated a controlled Event ID 4720 alert

## Guided practice

- [Software supply chain review](supply-chain-review/README.md) — fictional caption tool update, with an analyst worksheet and separate answer key. Investigation pending.

## Project Roadmap

- Publish original Python source, schema, fixtures, and verified offline run instructions
- Document a second controlled Wazuh endpoint event and record the triage decision and recommended response.
- Extend network traffic analysis with findings and recommendations
- Add Linux hardening and vulnerability assessment reports

[Back to portfolio](../README.md)
