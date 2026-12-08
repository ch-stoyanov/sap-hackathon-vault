# Week-by-Week Preparation Plan

## Month Before Hackathon

### Week -4: Discovery & Access

**Goal**: Get access to everything needed

- [ ] **LLM Proxy Team Meeting**
  - Schedule meeting with proxy team
  - Request API documentation
  - Understand authentication flow
  - Get test credentials
  - Ask about rate limits, best practices

- [ ] **Teams Setup Investigation**
  - Check with IT/security about bot permissions
  - Research Bot Framework vs. webhook options
  - Create test Teams channel for development
  - Document approval process if needed

- [ ] **Test Cluster Planning**
  - Identify which operators to deploy
  - Plan resource topology (CRD types, dependencies)
  - Request cluster provisioning (if needed)

---

### Week -3: Infrastructure Setup

**Goal**: All systems accessible and tested

- [ ] **Test Cluster Ready**
  - Cluster provisioned
  - Deploy 2-3 operators
  - Create sample CRDs
  - Verify monitoring works (Prometheus/Grafana)

- [ ] **LLM Proxy Validated**
  - Test API call successfully
  - Verify authentication
  - Understand response format
  - Test with sample prompts

- [ ] **Teams Integration Started**
  - Choose approach (Bot Framework vs. webhooks)
  - Complete any app registrations
  - Send first test message to Teams
  - Test receiving messages (if interactive)

- [ ] **Change Correlation Research**
  - Investigate deployment tracking mechanisms
  - Test querying deployment history
  - Verify Git commit linkage possible

---

### Week -2: Design Finalization

**Goal**: All design decisions made, ready to code

- [ ] **Architecture Locked In**
  - Finalize module structure
  - Define interfaces between components
  - Choose libraries and dependencies
  - Document data flows

- [ ] **CRD Scope Defined**
  - Pick 2-3 specific CRDs for MVP
  - Document their statuses and dependencies
  - Create example scenarios for testing

- [ ] **Prompt Engineering**
  - Draft LLM prompt templates
  - Test prompts with sample data
  - Refine based on responses

- [ ] **Alert Thresholds**
  - Define "normal" vs. "alert-worthy"
  - Set thresholds (e.g., >50 failures = alert)
  - Plan noise filtering logic

- [ ] **Message Formats**
  - Design daily report template
  - Design alert message format
  - Design query response format

---

### Week -1: Pre-work (Optional)

**Goal**: Hit ground running on Day 1

- [ ] **Project Scaffolding**
  - Create Git repo
  - Set up Go project structure
  - Add dependencies to go.mod
  - Create Dockerfile

- [ ] **Basic Integrations Working**
  - K8s API client connects to test cluster
  - Can list CRDs successfully
  - Can send message to Teams
  - Can call LLM proxy

- [ ] **Development Environment**
  - Kubeconfig configured
  - IDE set up for Go development
  - Test cluster access verified
  - All credentials/tokens saved securely

- [ ] **Final Prep**
  - Review architecture docs
  - Prepare demo script outline
  - Clear calendar for hackathon week

---

## Hackathon Execution: Flexible Timeline

**Note**: This is structured as a 5-day plan, but can be compressed to 2 days (MVP only) or extended beyond a week (with scope reduction if needed). Adjust based on actual progress and blockers.

### Minimum Viable (2 Days)
If time-constrained, focus only on:
- Day 1: Foundation + Daily Report
- Day 2: Simple Queries + Demo prep

### Full Feature Set (5-7 Days)
Follow the detailed breakdown below

---

## Daily Breakdown (5-Day Target)

### Monday: Foundation Day
**Goal**: All connections working, service deployed

**Morning**:
- [ ] Deploy service skeleton to cluster
- [ ] Configure ServiceAccount + RBAC
- [ ] Test K8s API access from pod

**Afternoon**:
- [ ] Implement Analyzer module basics (list CRDs)
- [ ] Implement Reporter module basics (send to Teams)
- [ ] Test end-to-end: query cluster → send message

**Success Criteria**: Service running in cluster, can query CRDs, can send Teams messages

---

### Tuesday: Daily Report Feature
**Goal**: First daily report sent successfully

**Morning**:
- [ ] Implement resource counting by status
- [ ] Implement anomaly detection logic
- [ ] Format report as structured message

**Afternoon**:
- [ ] Create CronJob for scheduling
- [ ] Test with sample data
- [ ] Refine report format based on feedback

**Success Criteria**: Scheduled daily report working, contains useful information

---

### Wednesday: Intelligence & Queries
**Goal**: Interactive queries working with LLM insights

**Morning**:
- [ ] Implement Query Handler module
- [ ] Parse simple queries ("how many failed resources")
- [ ] Route queries to analyzer

**Afternoon**:
- [ ] Implement dependency analysis
- [ ] Integrate LLM for root cause explanations
- [ ] Test interactive conversations in Teams

**Success Criteria**: Can ask questions in Teams and get intelligent answers

---

### Thursday: Change Correlation
**Goal**: Link deployments to failures

**Morning**:
- [ ] Implement Correlator module
- [ ] Track operator deployments
- [ ] Detect failure spikes

**Afternoon**:
- [ ] Link spikes to recent deployments
- [ ] Add to daily report
- [ ] Create alert for deployment-related failures

**Success Criteria**: Bot detects and reports deployment-caused failures

---

### Friday: Polish & Extensions
**Goal**: Demo-ready, extensions if time allows

**Morning**:
- [ ] Bug fixes and stability improvements
- [ ] Add smart noise filtering (if time)
- [ ] Add onboarding assistant queries (if time)

**Afternoon**:
- [ ] Testing with realistic scenarios
- [ ] Documentation
- [ ] Prepare demo presentation
- [ ] Dry-run demo

**Success Criteria**: Confident, polished demo ready

---

## Weekly Check-ins (Before Hackathon)

### Quick Status Template
Use this weekly to track progress:

```markdown
## Week -X Check-in

### Completed
- [ ] Item 1
- [ ] Item 2

### Blocked
- Issue: Description
- Owner: Who can unblock
- Next step: Action needed

### Next Week Focus
1. Priority 1
2. Priority 2
3. Priority 3
```

---

## Contact List

Build this list early:

- **LLM Proxy Team**: [Names, Slack/Teams handles]
- **IT/Security** (for Teams permissions): [Contact]
- **Cluster Admin** (if needed): [Contact]
- **External Operator Teams** (if questions arise): [Contacts]
- **Hackathon Coordinator**: [Contact]
