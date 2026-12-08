# Technical Constraints & Environment

## Hard Constraints

### Communication
- **Teams only** (Slack not allowed)
- Explore if other channels permitted (email, webhooks, web UI)

### LLM
- **Organization's LLM proxy only** (mandatory)
- Need to coordinate with proxy team for API details
- No direct access to external LLM APIs

### Authentication
- **POC**: Flexible approach (any method works)
- **Production**: TBD with security team if POC accepted

### Technology Stack
- **Language**: Go
- **Deployment**: Service in test cluster

### Timeline
- **Flexible duration**: Minimum 2 days, ideally 1 week
- If extends beyond 1 week, scope down to MVP
- Quality over speed - better to have solid POC than rushed implementation

---

## Cluster Environment

### Scale
- **Operators**: 20+ controllers/operators
- **Resources**: Varies by CRD type
  - Some CRDs: Few dozen to ~100 instances
  - Others: Up to 20k instances (e.g., namespace CRD)
  - ~20k namespaces total (most empty with few resources)

### Infrastructure
- Full prod-like setup: Vault secrets, ConfigMaps, monitoring
- Auto-deploy from Git main (10+ min pipeline delay)
- Fast reconciliation (1-2s typical)
- Mass reconciles every 10 hours

### Observability (Managed by SRE in Production)
- Prometheus
- Grafana
- Splunk
- Distributed tracing

**Note for Hackathon:** Test clusters will NOT have full observability stack. Observability integration will be research/proof-of-concept level only.

### CRD Characteristics
- **Interdependencies**: CRs can reference/depend on each other
- **Status fields**: Failures logged in CR status
  - `Created`
  - `FailingCreation`
  - `PendingCreation` (can be infinite/stuck)
  - `FailingDeletion`
  - Other custom statuses
- **External dependencies**: Some operators call external APIs (e.g., SonarQube)

### Operator Ownership
- Mix of internal and external teams
- Some teams less experienced (higher failure risk)

---

## Test Environment

**For Hackathon**:
- Small test cluster (not production)
- Same operators deployed
- Sample resources replicating real scenarios
- **Cannot use production cluster** (contains sensitive data)
- **No full observability stack** - Prometheus/Grafana/Splunk not replicated in test cluster
- Observability integration will be demonstrated conceptually or with minimal setup

---

## Known Failure Scenarios

1. **Status anomalies**: Resources stuck in failing/pending states
2. **Scaling issues**: Overnight resource spikes overwhelming operators
3. **Bad deployments**: Broken PRs auto-deployed, devs miss failures during pipeline delay
4. **Dependency failures**: CR A failing because CR B is missing/unhealthy
5. **External API issues**: Operator calls to external services failing
