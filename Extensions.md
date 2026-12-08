# Extensions & Nice-to-Haves

## ✅ Must Have

### 1. Change Correlation

**Problem**: Bad PRs auto-deploy to cluster, 10+ min pipeline delay means devs miss failures

**Solution**:
- Track Git commits → operator deployments (timestamp correlation)
- When failures spike after deployment, flag it immediately

**Example Output**:
- "Operator X v1.2.3 deployed 15 mins ago, 20 new failures since deployment"
- Link to commit/PR in Git
- Suggest rollback if pattern clear

**Implementation Notes**:
- Need mechanism to track Git → deployment mapping
  - Cluster labels on operator pods?
  - CI/CD system webhooks?
  - Parse deployment annotations?

**Value**: Catches problematic deployments in real-time, prevents extended outages

---

### 2. Smart Noise Filtering

**Problem**: Not all alerts need DoD attention (some auto-resolve)

**Solution**:
- Track failure patterns over time
- Learn which failures auto-resolve vs. need intervention
- Apply temporal thresholds

**Example Logic**:
- `CR X in PendingCreation for <5 mins` = normal (don't alert)
- `CR X in PendingCreation for >10 mins` = alert DoD
- `FailingCreation that resolves within 2 mins` = transient error (don't report in daily summary)

**Value**: Reduce alert fatigue, focus DoD on actionable issues

---

## ❌ Not Included (Reserved for "Solver" or Future Work)

### API Call Verification
- Testing external API calls (e.g., SonarQube)
- Diagnosing API permission issues
- **Rationale**: Reporter is read-only, no external API calls (reserved for Solver)

### Onboarding Assistant
- "Explain how namespace provisioning works"
- "Show me a healthy instance of CR Y"
- "What does operator X do?"
- **Rationale**: Future work, not in hackathon scope

### Metrics/Performance Monitoring Integration
- Operator reconciliation time tracking
- Historical performance graphs
- Prometheus/Grafana deep integration
- **Rationale**: Test cluster lacks full observability stack. Production integration can be demonstrated conceptually or with minimal proof-of-concept.

### Auto-remediation
- Fixing broken resources
- Restarting operators
- Modifying configurations
- **Rationale**: Too dangerous, needs separate "Solver" design with safeguards
