# Blocked Automations - Business Impact Review

## Summary
5 automations cannot be migrated as-is due to missing Insight objects. Determine if they're still needed for Relativity operations.

---

## 1️⃣ CM: Modify 'Customer Request Type' [JSON ID: 187]
**Status**: ENABLED  
**Project**: SDSD (16300)  
**Trigger**: Issue Created  
**Description**: Updates the Summary and Description fields of the 'Customer Request Type' JSD template when a change control is submitted.

**What it does**:
- Automatically modifies Summary and Description when a Customer Request Type issue is created
- Runs a Groovy script (second action)

**Insight Objects Used**: Not directly visible - uses Groovy script action

**Questions**:
- [ ] Is the "Customer Request Type" template still in use?
- [ ] Are the Summary/Description auto-updates critical?
- [ ] Can this work without Insight integration?

**Decision**: Keep / Skip / Modify

---

## 2️⃣ Harness CRs | Update Jira Issue with Assigned Team Insight Key [JSON ID: 305]
**Status**: ENABLED  
**Project**: SDSD (16300)  
**Trigger**: Issue Created  
**Description**: Sets the 'Assigned Team' Insight CMDB field from records created without data from Harness or other services.

**What it does**:
- Triggers when: Issue Type = 11600 AND Creator = svc_jira_harness AND Assigned Team (customfield_23101) is NOT EMPTY
- Executes Groovy script to set Assigned Team in Insight CMDB

**Insight Objects Used**: PDI-2177 (not found)

**Questions**:
- [ ] Are Harness CR integrations still active?
- [ ] Do you still use the service account "svc_jira_harness"?
- [ ] Is the Insight CMDB integration critical for Harness?
- [ ] Can Assigned Team be managed without Insight?

**Decision**: Keep / Skip / Modify

---

## 3️⃣ LogicGate→Jira Feature (FLA) and Assigned Team Synchronization [JSON ID: 378]
**Status**: ENABLED  
**Project**: CTE (13201)  
**Trigger**: Issue Created  
**Description**: Utilized by CTE project - syncs LogicGate features to Jira with team assignment.

**What it does**:
- Triggers when: Issue Type = 11601 (Feature)
- Executes Groovy script to sync LogicGate data with Jira features

**Insight Objects Used**: PDI-2177 (not found)

**Questions**:
- [ ] Is LogicGate integration still used by Relativity?
- [ ] Are LogicGate features actively synchronized to Jira?
- [ ] Is the Insight integration essential for this sync?
- [ ] Would losing this sync impact CTE project operations?

**Decision**: Keep / Skip / Modify

---

## 4️⃣ Productboard→Jira Feature (FLA) and Assigned Team Synchronization [JSON ID: 240]
**Status**: ENABLED  
**Project**: DEVOPS (11200), REL (11213)  
**Trigger**: Issue Created  
**Description**: Syncs Productboard features to Jira with team assignment.

**What it does**:
- Triggers when: Issue Type in [10000, 10001] (Features)
- Executes Groovy script to sync Productboard data

**Insight Objects Used**: PDI-2177 (not found)

**Questions**:
- [ ] Is Productboard integration still used?
- [ ] Are Productboard features actively synced to Jira?
- [ ] Is Insight integration critical for this automation?
- [ ] Does DEVOPS and REL depend on this sync?

**Decision**: Keep / Skip / Modify

---

## 5️⃣ Service Desk | Aggregate 'Request Participants' to 'Watchers' list [JSON ID: 253]
**Status**: ENABLED  
**Projects**: Multiple Service Desk projects (10 projects total)  
**Trigger**: Multiple Issue Events  
**Description**: Copies 'Request Participants' to the 'Watchers' list for Service Desk projects.

**What it does**:
- Runs on: Issue created, updated, etc. (multiple events)
- Executes Groovy script to aggregate request participants to watchers
- Applies to 10 Service Desk projects

**Insight Objects Used**: Not directly visible - uses Groovy script

**Questions**:
- [ ] Is it critical for Service Desk projects to have Request Participants added to Watchers?
- [ ] Does this automation improve visibility for service desk teams?
- [ ] Can this work with alternative logic without Insight?

**Decision**: Keep / Skip / Modify

---

## Migration Options for Each

### Option A: SKIP
Don't migrate the automation - disable it in Cloud

### Option B: REMOVE INSIGHT REFERENCES  
Modify the automation JSON to remove Insight object references and keep the core logic

### Option C: MODIFY IN CLOUD
Migrate the automation but manually rebuild the Insight integration in Cloud

### Option D: INVESTIGATE & RECREATE
Determine what these Insight objects should be in Cloud and properly map them

---

## Next Steps

1. **Review each automation** and mark Keep/Skip/Modify for each
2. **Check with business owners** (CTE, DEVOPS, REL, SDSD teams)
3. **Provide decision** for each automation
4. I'll generate the appropriate Cloud automations or skip them

---

**Please indicate for each:**
- [ ] 187 - CM: Modify 'Customer Request Type': **KEEP / SKIP / MODIFY**
- [ ] 305 - Harness CRs: **KEEP / SKIP / MODIFY**
- [ ] 378 - LogicGate Sync: **KEEP / SKIP / MODIFY**
- [ ] 240 - Productboard Sync: **KEEP / SKIP / MODIFY**
- [ ] 253 - Service Desk Aggregate: **KEEP / SKIP / MODIFY**
