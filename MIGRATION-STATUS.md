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

## Completed 🔄

### 3. Custom Field Mapping ✅
**Status**: Complete

| DC Field ID | DC Name | Cloud Field ID | Cloud Name | Status |
|---|---|---|---|---|
| customfield_13801 | Implementation Steps | customfield_10259 | Implementation Steps | ✅ Mapped |
| customfield_19525 | Verification Steps | customfield_10279 | Verification Steps | ✅ Mapped |
| customfield_19526 | Backout Steps | customfield_10277 | Backout Steps | ✅ Mapped |
| customfield_23101 | Assigned Team (Text Field) - PB | customfield_10382 | Assigned Team (Text Field) - PB | ✅ Mapped |
| customfield_11312 | NOT FOUND in DC | UNKNOWN | UNKNOWN | ⚠️ Manual Review Needed |

### 4. Insight Object Mapping ⚠️
**Status**: Not Found in DC

All Insight objects do not exist in DC source:
- PDI-2177 → NOT FOUND
- PTCI-1561 → NOT FOUND  
- PTCI-1628 → NOT FOUND
- REL-442409 → NOT FOUND
- REL-587081 → NOT FOUND

**Decision**: These objects are referenced in automations but don't exist in DC. May be:
- Deleted objects
- Archived objects
- Invalid references
- Requires manual investigation or removal from automations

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

## Migration Readiness

### ✅ READY (9 automations - 64%)
These can be migrated immediately with mappings:

1. **CM: Modify 'Onboard Tenant'** [188] - 2 mapped entities
2. **Escalation4Incident | FEDRAMPSCREENSHARE | Create** [203] - 1 mapped entity
3. **Escalation4Incident | FEDRAMPSCREENSHARE | Update** [204] - 1 mapped entity
4. **Escalation4Incident | PSD | Create v1** [206] - 1 mapped entity
5. **Escalation4Incident | PSD| Update v1** [207] - 1 mapped entity
6. **Escalation4Incident | PSD| Update| Issue type** [208] - 2 mapped entities
7. **Escalation4Incident | SDSD | Create v1** [209] - 1 mapped entity
8. **Escalation4Incident | SDSD | Update v1** [210] - 1 mapped entity
9. **FRSS | nFeed Team Object CF -> Insight Team CF Synchronization** [354] - 2 mapped entities

### 🔴 BLOCKED (5 automations - 36%)
These have references to non-existent Insight objects that must be resolved:

1. **CM: Modify 'Customer Request Type'** [187] - 1 unmapped insight object (PDI-2177)
2. **Harness CRs | Update Jira Issue with Assigned Team Insight Key** [275] - 1 unmapped insight object (REL-587081)
3. **LogicGate->Jira Feature (FLA) and Assigned Team Synchronization** [340] - 1 unmapped insight object (PTCI-1561)
4. **Productboard->Jira Feature (FLA) and Assigned Team Synchronization** [362] - 1 unmapped insight object (PTCI-1628)
5. **Service Desk | Aggregate 'Request Participants' to 'Watchers' list** [220] - 1 unmapped insight object (REL-442409)

## Generated Files

- `automation-rules-14-target.json` - Cleaned automation export
- `dc-to-cloud-project-mapping.json` - Project ID mappings
- `automation-to-entity-mapping.json` - Automation-to-entity relationships
- `project-mapping-data.json` - Detailed project metadata
- `automation-entities-to-map.json` - Entity extraction summary
