A4J DC → Cloud Migration — Summary README

Overview

This repository branch (jaxativity-a4j-dc-to-cloud-migration) contains work to migrate 14 Automation-for-Jira (A4J) rules from the Data Center export to Jira Cloud.

High-level actions performed

- Extracted 14 target automations from a 378-rule DC export (automation-rules-14-target.json).
- Parsed and audited entity references (projects, custom fields, Insight objects).
- Mapped 15 DC project IDs → Cloud project IDs (dc-to-cloud-project-mapping.json).
- Mapped 4/5 custom fields; one field (customfield_11312) marked UNKNOWN (custom-field-mapping.json).
- Generated 14 Cloud-ready automation JSON files in cloud-automations/ with ID substitutions applied.
- Reviewed 5 automations using Groovy (embedded Insight references); documented blocked automations and remediation steps.
- Updated CM: Modify 'Customer Request Type' automation:
  - Replaced legacy ScriptRunner Groovy action with native A4J edit action
  - Updated JQL condition to: cf[10010] = "Install Relativity Application"
  - File: cloud-automations/cloud-automation-12d-187-CM-Modify-Customer-Request-Type.json
- Created final migration summary: MIGRATION-COMPLETE.md

Files created or updated

- automation-rules-14-target.json
- cloud-automations/* (14 JSON files)
- dc-to-cloud-project-mapping.json
- custom-field-mapping.json
- automation-to-entity-mapping.json
- automation-entities-to-map.json
- blocked-automations-analysis.json (untracked; now committed)
- MIGRATION-COMPLETE.md
- README-MIGRATION.md (this file)

Notes & validation

- The CM automation's edit action uses a smart-value conditional: {{#if(issue.Application.R1 Approved)}}Standard{{else}}Normal{{/}}. Validate the smart-value path (issue.Application.R1 Approved) and whether Cloud expects the custom field numeric ID (customfield_x). If Cloud requires numeric ID, update the edit action to reference the customfield_x value.
- 4 automations include Groovy scripts referencing Insight/Assets objects; these must be validated for Cloud compatibility and Insight availability.

Next steps

1. Validate Change Type custom field ID in Cloud (or provide the ID and I'll update the JSON).
2. Extract and review Groovy scripts for automations #11-14; update to native A4J where possible.
3. Import 9 ready automations to Cloud dev for testing.
4. Update and import modified automations; validate behavior and enable.

Contact

- Jax Kane <jax.kane@relativity.com>

Branch: jaxativity-a4j-dc-to-cloud-migration
Repository: jaxativity/Automation-for-Jira
