# Next Steps & Open Questions

## Timeline

- **Now**: ~1 month before hackathon
- **Hackathon Duration**: Flexible
  - Minimum: 2 days (bare MVP)
  - Target: 5-7 days (full feature set)
  - Extended: >1 week (scope down to MVP if needed)
  - **Philosophy**: Quality over speed

---

## Before Hackathon (Next 4 Weeks)

### Week -4 to -3: Prerequisites

#### 1. LLM Proxy Integration
- [ ] Contact LLM proxy team
- [ ] Get API documentation
  - Endpoint URL
  - Authentication method (API key, OAuth, etc.)
  - Request/response format (OpenAI-compatible? Custom?)
  - Rate limits and quotas
- [ ] Test basic API call
- [ ] Understand context window limits

#### 2. Test Cluster Setup
- [ ] Provision test cluster
- [ ] Deploy subset of operators (choose 2-3 most critical/failure-prone)
- [ ] Create sample CRs to replicate real scenarios
- [ ] Configure monitoring (Prometheus, Grafana)- probably we will not do this
- [ ] Verify secrets/ConfigMaps setup

#### 3. Teams Integration Research
- [ ] Confirm Teams bot permissions with IT/security
- [ ] Decide: Bot Framework vs. webhooks
- [ ] Create test Teams channel
- [ ] Get necessary credentials/app registrations
- [ ] Test sending/receiving messages

#### 4. Change Correlation Investigation
- [ ] Identify how Git commits → deployments are tracked
  - Pod labels?
  - Annotations?
  - CI/CD webhooks?
- [ ] Test retrieving deployment history
- [ ] Verify timestamp accuracy

---

### Week -2 to -1: Preparation

#### 5. Architecture Finalization
- [ ] Choose specific CRDs to support in MVP (2-3 types)
- [ ] Define CR dependency mappings
- [ ] Design alert thresholds (what's "too many" failures?)
- [ ] Create prompt templates for LLM
- [ ] Sketch out message formats for Teams

#### 6. Development Environment
- [ ] Set up Go development environment
- [ ] Install `client-go` and dependencies
- [ ] Create project structure/repo
- [ ] Set up kubeconfig access to test cluster

#### 7. Pre-work (Optional)
- [ ] Scaffold basic Go service structure
- [ ] Implement K8s API client connection
- [ ] Test querying CRDs
- [ ] Test LLM proxy connection

---

## Hackathon Week: Suggested Schedule

### Day 1: Foundation
- [ ] Deploy service skeleton to cluster
- [ ] ServiceAccount + RBAC configuration
- [ ] K8s API client: list CRDs, parse statuses
- [ ] Basic Teams webhook (send message)
- [ ] LLM proxy integration (first successful call)

### Day 2: Core Reporter
- [ ] Analyzer module: resource counting by status
- [ ] Daily report logic (CronJob trigger)
- [ ] Format and send daily report to Teams
- [ ] Test with sample data

### Day 3: Queries + Intelligence
- [ ] Query handler: parse Teams messages
- [ ] Simple queries: "How many failed resources?"
- [ ] LLM-powered insights: dependency analysis
- [ ] Test interactive queries in Teams

### Day 4: Change Correlation
- [ ] Correlator module: track deployments
- [ ] Detect failure spikes after deployments
- [ ] Link to Git commits/PRs
- [ ] Add to daily report and alerts

### Day 5: Polish + Extensions
- [ ] Smart noise filtering (if time)
- [ ] Real-time alerts for anomalies
- [ ] Onboarding assistant queries (if time)
- [ ] Testing, bug fixes, documentation
- [ ] Prepare demo

---

## Open Questions (To Resolve)

### Critical (Needed for MVP)
1. **LLM Proxy**:
   - API format and authentication?
   - Rate limits and quotas?
   - Context window size?

2. **Teams Integration**:
   - Bot Framework or webhooks?
   - Permissions/approvals needed?
   - App registration process?

3. **Change Correlation**:
   - How to track Git commit → deployment mapping?
   - Where is deployment metadata stored?

4. **CRD Prioritization**:
   - Which 2-3 CRDs are most critical/failure-prone?
   - What are their dependency relationships?

### Nice-to-Have (Can decide later)
5. **Communication Channels**:
   - Besides Teams, what else is allowed? (Email, webhooks, web UI?)

6. **Storage**:
   - Do we need persistent storage for trends?
   - Or in-memory state sufficient?

7. **Alert Thresholds**:
   - What counts as "too many" failures?
   - How often to check for anomalies?

8. **Scope Boundaries**:
   - Which operators are in/out of scope?
   - Any CRDs we should explicitly skip?

---

## Success Criteria

### MVP (Must Have by End of Week)
- ✅ Daily morning report sent to Teams
- ✅ Natural language queries working ("How many failed resources?")
- ✅ Change correlation detecting post-deployment failures
- ✅ Dependency analysis explaining "CR A fails because CR B is missing"
- ✅ Deployed and running in test cluster

### Stretch Goals (Nice to Have)
- ✅ Smart noise filtering reducing false alerts
- ✅ Onboarding assistant answering "how does X work"
- ✅ Real-time alerts for anomalies
- ✅ API call verification (testing external service connectivity)

### Demo Requirements
- Live demo in Teams channel
- Show daily report
- Execute interactive queries
- Demonstrate change correlation
- Explain dependency analysis

---

## Risk Mitigation

### Risk: LLM Proxy Integration Issues
- **Mitigation**: Test early (Week -3), have fallback to simple rule-based logic

### Risk: Teams Integration Complexity
- **Mitigation**: Start with simple webhooks, upgrade to Bot Framework only if time allows

### Risk: Change Correlation Data Unavailable
- **Mitigation**: This is extension feature, not MVP blocker

### Risk: Test Cluster Not Ready
- **Mitigation**: Can use local kind/minikube with simplified setup

### Risk: Scope Creep
- **Mitigation**: Stick to MVP features, park extensions for "if time allows"
