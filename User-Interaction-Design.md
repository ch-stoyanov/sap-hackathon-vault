# User Interaction Design

**Date:** 2026-04-01  
**Status:** Approved Approach

---

## User Personas

### 1. Tech Users (High to Super-High Knowledge)
- Developers, SREs, platform engineers
- Some built the Reporter themselves
- Need flexibility and detail

### 2. Non-Tech Users (Average Admin Knowledge)
- Mix of PM and admin roles
- Technically savvy but don't develop
- Need simpler explanations, not UI/buttons
- Have legitimate access to cluster information

**Note:** All users have org-internal access (Teams channel, potentially cluster). No external users.

---

## Interaction Modes

### Minimum (MVP - Must Have)

#### 1. Passive Consumption (All Users)
**What:**
- Daily morning reports posted to Teams channel (8 AM)
- Real-time alerts when issues detected
- Users read, no interaction required

**Implementation:**
- Teams incoming webhook (outbound from cluster only)
- No ingress needed

**Example Messages:**
```
🌅 Daily DoD Report - 2026-04-01

✅ 1,234 resources healthy
⚠️  15 pending (normal reconciliation)
❌  3 failing (need attention)

Critical Issues:
- Certificate system: 15 failures (likely related to v1.2.3 deployment 2h ago)
- Namespace: myapp - stuck in Terminating (investigate)

Overnight Changes:
- Cert-manager operator deployed v1.2.3 at 02:15
- 20 new CRs created in production namespace

[Full details available via @DoD-Assistant query]
```

#### 2. Tech User Direct Access (Tech Only)
**What:**
- kubectl exec into Reporter pod
- CLI interface for queries
- Scriptable, fast, no Teams dependency

**Implementation:**
```bash
kubectl exec -it dod-assistant-pod -n dod-assistant -- /bin/sh

# Interactive mode
> query "Why is myapp/certificate-123 failing?"
> status --namespace myapp
> analyze certificate myapp/certificate-123

# One-liner
kubectl exec dod-assistant-pod -n dod-assistant -- query "show failing CRs"
```

**Use Cases:**
- Debugging the Reporter itself
- Quick queries from terminal
- Scripting/automation
- Works even if Teams is down

---

### Target (If Time/Ingress Available)

#### 3. Interactive Queries via Teams (All Users)
**What:**
- Natural language queries in Teams
- @mention bot or direct message
- Bot responds in thread

**Requirements:**
- Ingress or exposed endpoint for Teams webhook
- Bidirectional Teams integration

**Example Interactions:**

**Tech User (detailed query):**
```
User: @DoD-Assistant explain why myapp/certificate-123 is failing, 
      include dependencies and recent operator changes

Bot: [detailed technical response with dependencies, logs references, git commits]
```

**Non-Tech User (simple query):**
```
User: @DoD-Assistant how many resources are failing?

Bot: Currently 3 resources failing:
     - 15 Certificates in myapp namespace (cert-manager issue)
     - 1 Namespace stuck in Terminating
     
     These are being investigated by DoD team.
```

**Tech User (specific analysis):**
```
User: @DoD-Assistant what changed in the last hour?

Bot: Recent Changes (last 60 mins):
     - Operator deployment: cert-manager v1.2.3 at 08:15
       - Git commit: abc123 by user@company
       - 15 failures detected 10 mins after deployment
     - 5 new CRs created in prod namespace
     - 2 Secrets rotated (vault-auth, database-creds)
```

**Implementation:**
- Teams outgoing webhook → in-cluster endpoint
- Requires Service + Ingress OR port-forward for POC
- Parse @mentions, route to query handler
- Respond in same thread

---

## Communication Style

### Tech Users
- **Detailed** technical information
- Include resource names, namespaces, timestamps
- Reference logs, git commits, specific fields
- Use technical terminology
- Provide actionable commands (kubectl, git)

**Example:**
```
Certificate myapp/certificate-123 (FailingCreation, 45m)

Root Cause:
- Missing Secret: myapp/tls-issuer-token
- Secret deleted: 50m ago (Git commit abc123 by user@company)
- cert-manager v1.11.0 requires this Secret for ACME authentication

Dependencies:
- Ingress: myapp/web-ingress (waiting, status: PendingCertificate)
- Related failures: 3 other Certificates (same Secret)

Recent Changes:
- cert-manager operator v1.2.3 deployed 2h ago (Git SHA: def456)
- 15 Certificates failed since deployment

Logs: kubectl logs -n cert-manager cert-manager-pod --tail=50
Git: https://git.company.com/platform/cert-manager/commit/abc123

Recommendation: Restore Secret or rollback cert-manager to v1.2.2
```

### Non-Tech Users
- **Simplified** explanations (but not dumbed down)
- Focus on impact and status
- Avoid low-level details unless asked
- Use clear, direct language
- Provide context (what, why, impact)

**Example:**
```
3 resources are currently failing:

1. Certificate System Issue (15 failures)
   - What: SSL/TLS certificates not being issued
   - Why: Recent cert-manager update is incompatible with current config
   - Impact: New HTTPS services can't be deployed
   - Status: DoD team investigating

2. Namespace Cleanup Stuck (1 namespace)
   - What: Old namespace won't delete
   - Why: Resource cleanup is stuck
   - Impact: Low (isolated to dev environment)
   - Status: Will be resolved manually

All critical services are healthy. No customer impact.
```

---

## Prerequisites to Research

### 1. Teams Integration Research
**Topic:** How to integrate with Microsoft Teams

**Questions:**
- What's the difference between incoming vs. outgoing webhooks?
- How to set up bot @mentions?
- How to send formatted messages (markdown, cards)?
- Do we need Azure AD app registration?
- Can we use simple webhooks or need Bot Framework?
- Authentication options for webhooks?
- Rate limits and restrictions?

**Action:** Add to [[Pre-Hackathon-Checklist]]

### 2. Ingress Availability
**Topic:** Can test cluster expose endpoints for Teams webhook?

**Questions:**
- Does test cluster support Ingress?
- Can we get public endpoint or only internal?
- Alternative: VPN tunnel, ngrok-like solution?
- Port-forward sufficient for POC?

**If No Ingress Available:**
- Fallback: Minimum scope (passive + kubectl exec)
- Demo interactive queries via port-forward or manual trigger

**Action:** Add to [[Pre-Hackathon-Checklist]]

---

## Hackathon Scope Decision Tree

```
START
  │
  ├─ Daily Reports + Alerts (Teams) ✅ ALWAYS
  │
  ├─ kubectl exec queries ✅ ALWAYS (zero extra work)
  │
  └─ Interactive Teams queries ❓ IF TIME AND INGRESS
      │
      ├─ YES → Full interactive mode
      │
      └─ NO → Demo with port-forward or "future work"
```

---

## Implementation Priority

### Week 1 (Hackathon)

**Days 1-3: Core (Minimum Scope)**
1. K8sGPT deployment with custom analyzers
2. Teams Bridge: Daily reports (outbound webhook)
3. Teams Bridge: Real-time alerts (outbound webhook)
4. CLI interface in pod (query command)
5. Test: kubectl exec queries work

**Days 4-5: Interactive (If Ingress Available)**
6. Teams outgoing webhook handler
7. Parse @mentions and queries
8. Route to query handler
9. Respond in Teams threads
10. Test: Both tech and non-tech queries

**Day 5: Polish**
- Testing with realistic data
- Documentation
- Demo preparation

---

## Demo Flow

### Minimum Scope Demo (No Ingress)
1. **Show passive reporting:**
   - Open Teams channel
   - Show daily report posted at 8 AM
   - Trigger failure → show real-time alert appears

2. **Show kubectl exec (tech user):**
   - Terminal: `kubectl exec -it dod-assistant-pod -- query "show failures"`
   - Show detailed response
   - Explain: "Tech users can query directly from terminal"

3. **Explain future:**
   - "Interactive Teams queries will be added"
   - Show architecture diagram with Teams bidirectional flow

### Full Scope Demo (With Ingress)
1. **Show passive reporting:** (same as above)

2. **Show non-tech user query:**
   - In Teams: `@DoD-Assistant how many failures?`
   - Show simple, clear response

3. **Show tech user query:**
   - In Teams: `@DoD-Assistant analyze certificate myapp/cert-123`
   - Show detailed technical response

4. **Show kubectl exec (tech alternative):**
   - Briefly show: "Tech users can also use CLI"

---

## Authentication & Authorization

### For Hackathon POC
- **Teams channel:** Private channel, only authorized users
- **kubectl access:** Standard K8s RBAC (already controlled)
- **No per-query auth:** Trust everyone in the channel

### For Production (Future)
- Teams user identity verification
- Role-based access (tech vs. non-tech)
- Audit log of all queries
- Rate limiting per user

---

## Success Criteria

### Minimum Scope
- ✅ Daily report appears in Teams at 8 AM
- ✅ Real-time alert within 2 mins of failure
- ✅ kubectl exec queries return correct answers
- ✅ Reports are clear and actionable

### Full Scope
- ✅ All of above, plus:
- ✅ Teams @mention queries work
- ✅ Responses appropriate for user type (tech vs. non-tech)
- ✅ <5 second response time for queries

---

## References

- [[Architecture|System Architecture]]
- [[Core-Functionality|Core Features]]
- [[Pre-Hackathon-Checklist|Prerequisites]]
