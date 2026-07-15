# A4J DC-to-Cloud Migration Status

## Completed Tasks ✓

### 1. JSON Extraction & Cleanup
- ✅ Extracted 14 target automations from 378 total DC rules
- ✅ Created cleaned JSON: `automation-rules-14-target.json` (207 KB)
- ✅ Validated all 14 automations present

### 2. Project ID Mapping
- ✅ Mapped all 15 DC Project IDs to Cloud equivalents
- ✅ Created `dc-to-cloud-project-mapping.json`

| DC Project ID | DC Key | Cloud Project ID | Cloud Key | Project Name |
|---|---|---|---|---|
| 11200 | DEVOPS | 10122 | DEVOPS | ENG: DevOps |
| 11213 | REL | 10124 | REL | ENG: Relativity |
| 13201 | CTE | 10041 | CTE | Compliance Test & Evidence |
| 16100 | FRSS | 10078 | FRSS | FedRAMP Screen Share |
| 16300 | SDSD | 10125 | SDSD | Service Delivery Service Desk |
| 16800 | ITS | 10046 | ITS | IT Support |
| 17200 | BI | 10049 | BI | Business Intelligence Service Desk |
| 17600 | FAC | 10045 | FAC | Facilities |
| 17601 | PFC | 10080 | PFC | Portal Feedback Committee |
| 18000 | HRSD | 10035 | HRSD | Relativity Human Resources Support Desk |
| 18100 | SDOSD | 10040 | SDOSD | Relativity Success |
| 18200 | PSD | 10123 | PSD | Product Service Desk |
| 18500 | SECSD | 10053 | SECSD | Security Service Desk |
| 19000 | FINSD | 10062 | FINSD | Finance Service Desk |
| 19200 | SALESSD | 10075 | SALESSD | Sales / Revenue Operations Support Center |

## In Progress 🔄

### 3. Custom Field Mapping
**Status**: Awaiting DC field names

Need to identify Cloud equivalents for DC custom fields:
- `customfield_11312` → Cloud ?
- `customfield_13801` → Cloud ?
- `customfield_19525` → Cloud ?
- `customfield_19526` → Cloud ?
- `customfield_23101` → Cloud ?

### 4. Insight Object Mapping
**Status**: Pending

Need to find Cloud Insight module equivalents for DC objects:
- PDI-2177
- PTCI-1561
- PTCI-1628
- REL-442409
- REL-587081

## Entity Reference Summary

**14 Automations** covering:
- **15 Projects** ✅ Mapped
- **5 Custom Fields** 🔄 Pending DC names
- **5 Insight Objects** ⏳ Pending mapping

### Automations by Entity Count

| Automation | Rule ID | Projects | Custom Fields | Insight Objects | Status |
|---|---|---|---|---|---|
| CM: Modify 'Customer Request Type' | 187 | 1 | 0 | 1 | 🔄 Pending insight obj |
| CM: Modify 'Onboard Tenant' | 188 | 1 | 4 | 0 | 🔄 Pending CF mapping |
| Escalation4Incident \| FEDRAMPSCREENSHARE \| Create | 203 | 1 | 0 | 0 | ✅ Ready |
| Escalation4Incident \| FEDRAMPSCREENSHARE \| Update | 204 | 1 | 0 | 0 | ✅ Ready |
| Escalation4Incident \| PSD \| Create v1 | 206 | 1 | 1 | 0 | 🔄 Pending CF mapping |
| Escalation4Incident \| PSD\| Update v1 | 207 | 1 | 1 | 0 | 🔄 Pending CF mapping |
| Escalation4Incident \| PSD\| Update\| Issue type | 208 | 1 | 1 | 0 | 🔄 Pending CF mapping |
| Escalation4Incident \| SDSD \| Create v1 | 209 | 1 | 1 | 0 | 🔄 Pending CF mapping |
| Escalation4Incident \| SDSD \| Update v1 | 210 | 1 | 0 | 0 | ✅ Ready |
| FRSS \| nFeed Team Object CF -> Insight Team CF Sync | 230 | 1 | 1 | 0 | 🔄 Pending CF mapping |
| Harness CRs \| Update ... Assigned Team Insight Key | 275 | 1 | 1 | 1 | 🔄 Pending CF + insight obj |
| LogicGate->Jira Feature (FLA) and Assigned Team Sync | 340 | 1 | 1 | 1 | 🔄 Pending CF + insight obj |
| Productboard->Jira Feature (FLA) and Assigned Team Sync | 362 | 2 | 1 | 1 | 🔄 Pending CF + insight obj |
| Service Desk \| Aggregate 'Request Participants' | 220 | 10 | 0 | 1 | 🔄 Pending insight obj |

## Next Steps

1. **Provide DC Custom Field Names** (for mapping)
   - What are customfield_11312, 13801, 19525, 19526, 23101?

2. **Map Insight Objects** 
   - Identify Cloud Insight module equivalents

3. **Generate Migrated Automation JSONs**
   - Create new automation files with Cloud IDs

4. **Validate & Test**
   - Import automations to Cloud
   - Test execution in Cloud environment

## Generated Files

- `automation-rules-14-target.json` - Cleaned automation export
- `dc-to-cloud-project-mapping.json` - Project ID mappings
- `automation-to-entity-mapping.json` - Automation-to-entity relationships
- `project-mapping-data.json` - Detailed project metadata
- `automation-entities-to-map.json` - Entity extraction summary
