# Pre-Hackathon Checklist

**Hackathon Date:** ~1 month from now (Early May 2026)  
**Approach:** Extend K8sGPT with custom analyzers + Teams bridge

---

## Critical Path Items (Must Complete)

### 1. K8sGPT Research & Validation ⭐ HIGH PRIORITY

**Goal:** Understand K8sGPT architecture, validate it works with internal LLM proxy

**Tasks:**
- [x] **Read K8sGPT documentation thoroughly** ✅ DONE
  - Architecture overview
  - Analyzer patterns and interfaces
  - Operator deployment guide
  - LLM backend configuration
  - Custom analyzer development guide
  
- [x] **Study existing analyzer code** ✅ DONE
  - Clone K8sGPT repo: `git clone https://github.com/k8sgpt-ai/k8sgpt.git`
  - Review analyzer examples:
    - `pkg/analyzer/pod.go`
    - `pkg/analyzer/deployment.go`
    - `pkg/analyzer/statefulset.go`
  - Understand `common.Result` and `common.Failure` structures
  - Study analyzer registration/filter system
  
- [x] **Test K8sGPT CLI locally** ✅ DONE
  - Installed: v0.4.31 via Homebrew
  - Tested with Gardener cluster
  - Understand filters and analyzers
  
- [x] **K8sGPT Operator exploration** ✅ DONE
  - Reviewed operator architecture
  - Understand CRD patterns
  
- [ ] **Write custom analyzers** - DEFERRED TO HACKATHON
  - Will be done during hackathon with actual operator CRDs
  
- [ ] **Validate scale claims**
  - Research: Has anyone documented K8sGPT performance with 20k+ resources?
  - If not documented: Plan load test strategy
  - Document findings and fallback plan if scale issues found

**Resources:**
- GitHub: https://github.com/k8sgpt-ai/k8sgpt
- Operator: https://github.com/k8sgpt-ai/k8sgpt-operator
- Docs: https://docs.k8sgpt.ai
- Setup tracking: [[K8sGPT-Setup-and-Config]]

**Estimated Time:** 4-6 hours spread across 1-2 weeks

---

### 2. Internal LLM Proxy Integration ⭐ HIGH PRIORITY

**Goal:** Confirm K8sGPT works with org's LLM proxy

**Tasks:**
- [ ] **Contact LLM Proxy Team**
  - Schedule meeting/call
  - Request documentation:
    - API endpoint URL
    - Authentication method (API key, OAuth, mTLS?)
    - Request/response format (OpenAI-compatible? Custom?)
    - Rate limits and quotas
    - Context window size
    - Supported models
  - Get test credentials for development
  - Ask about best practices and known issues
  
- [ ] **Test LLM Proxy API**
  - Make basic REST call with curl/Postman
  - Verify authentication works
  - Test with sample prompt
  - Measure response time
  - Check if format is OpenAI-compatible
  - **Document request/response format, error handling, rate limits** ⭐ NEW
  
- [ ] **Configure K8sGPT with internal proxy**
  - If OpenAI-compatible: `k8sgpt auth add --backend openai --baseurl <your-proxy-url>`
  - If custom: Use `customrest` backend or contribute adapter code
  - Test end-to-end: K8sGPT analyze → internal proxy → response
  - Verify anonymization works: `k8sgpt analyze --explain --anonymize`
  - **Document integration steps and any issues encountered** ⭐ NEW

**Contacts:**
- LLM Proxy Team: [Fill in names/contacts]

**Estimated Time:** 3-4 hours (depends on proxy team responsiveness)

---

### 3. Test Cluster Setup ⭐ CRITICAL - DO EARLY

**Goal:** Have working test cluster(s) with operators deployed BEFORE hackathon

**Why Early:** Cluster provisioning can take time (approvals, setup, networking)

**IMPORTANT:** Plan for multi-user access - other team members may need to use these clusters during hackathon

**Tasks:**
- [x] **Determine cluster requirements** ✅ DONE
  - Decision: Gardener shoots for test clusters
  - Size/nodes needed (enough to run 2-3 operators + sample CRDs)
  - Access requirements (kubectl, internal network, Git access)
  - Monitoring setup (Prometheus/Grafana if needed)
  - **Multi-user access:** How many people need access? (teammates, collaborators)
  
- [x] **Request/provision cluster(s)** ✅ DONE
  - Gardener shoots created successfully
  - Admin access confirmed
  - See [[setup guide/Setup Guide|Gardener Setup Guide]] for connection details
  
- [ ] **Set up multi-user access (SIMPLE APPROACH)**
  - [x] Get cluster admin access working ✅ DONE
  - [ ] Create simple README with setup instructions for teammates
  - [ ] Test: Have one teammate try to access cluster
  - Everyone gets admin access - fast and simple
  - See [[Multi-User-Cluster-Access|Multi-User Access Guide]] and [[setup guide/Setup Guide|Gardener Setup Guide]] for details
  
- [ ] **Select operators for POC**
  - Pick 2-3 operators that are:
    - High failure rate (most valuable to monitor)
    - Representative of different patterns
    - Well-documented (easier to understand CRD structure)
  - Document their CRD types and status fields
  
- [ ] **Deploy operators to test cluster**
  - Install operator Helm charts / manifests
  - Configure with test credentials (Vault secrets, ConfigMaps)
  - Verify operators are running
  
- [ ] **Create sample CRs**
  - Create healthy instances (10-20 per operator)
  - Create failing instances (5-10 per operator)
  - Document expected behaviors
  - Create scenarios:
    - Dependency failures (CR A depends on CR B)
    - Resource quota issues
    - Configuration errors
    - External API failures
  
- [ ] **Monitoring setup (SIMPLIFIED)**
  - ❌ Skip full Prometheus/Grafana setup (not worth it for temp cluster)
  - ✅ Verify kubectl logs and events work
  - ✅ Optional: Check if metrics-server is available (kubectl top)
  - See [[Observability-Strategy|Observability Strategy]] for details

**Important Notes:**
- Cannot use production cluster (has real data) - this is test/synthetic only
- Plan for 3-5 users minimum (you + teammates)
- Everyone gets admin access - coordinate in Teams to avoid conflicts

**Estimated Time:** 1-2 weeks (includes waiting for approvals/provisioning)

---

### 4. Teams Integration Setup

**Goal:** Confirm Teams bot/webhook permissions and get test environment ready

**Tasks:**
- [x] **Research Teams Integration** ✅ DONE
  - Company uses OAuth2-authenticated Power Automate webhooks
  - Reference: Internal SharePoint guide (Calling the Webhook Endpoint using Power Shell script)
  - Authentication: OAuth2 Client Credentials flow (Client ID, Tenant ID, Secret from KeyVault)
  - Scope: `https://service.flow.microsoft.com//.default`
  - Documentation: https://learn.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook
  
- [x] **Get webhook credentials** ✅ DONE
  - Obtained Client ID, Tenant ID, Teams webhook endpoint URL
  - Secret stored in Azure KeyVault (accessible via portal)
  - All credentials acquired for testing
  
- [x] **Test webhook from terminal** ✅ DONE
  - Successfully tested with curl (no PowerShell needed)
  - Method: Two-step process
    1. Get OAuth token: `curl -X POST https://login.microsoftonline.com/{tenant}/oauth2/v2.0/token`
    2. Send message: `curl -X POST {webhook_url} -H "Authorization: Bearer {token}"`
  - Confirmed messages appear in Teams channel
  - Note: PowerShell approach from SharePoint guide also viable, but curl is simpler for Mac/Linux
  
- [x] **Confirm one-directional notifications work** ✅ DONE
  - Outbound notifications to Teams: Working
  - User mentions (@): Not supported in simple webhook format (limitation noted)
  - Adaptive Cards: Possible format option (not yet tested)
  - **Decision: One-way notifications to Teams are viable for hackathon MVP**
  
- [ ] **Check Ingress Availability** - CRITICAL FOR INTERACTIVE QUERIES
  - Does test cluster support Ingress/LoadBalancer?
  - Can we expose public endpoint for Teams webhook callback?
  - Alternative options if no public endpoint:
    - Internal-only endpoint (if Teams can reach it)
    - VPN/tunnel solution
    - Port-forward for POC demo
  - **Decision point:** If no ingress → fallback to minimum scope (passive reporting only)
  
- [ ] **Test webhook from Gardener cluster** - DEFERRED TO HACKATHON
  - Will test during hackathon when building Teams Bridge service
  - Deploy simple pod in test cluster
  - Include OAuth2 authentication in Go code
  - Send test message to Teams from pod
  - Verify network connectivity works (cluster → Azure AD → Teams)

**Contacts:**
- IT/Security for Teams permissions: [Fill in contact]

**Estimated Time:** 2-3 hours (+ waiting for approvals) + research time

---

### 5. CRD Analysis & Prioritization

**Goal:** Understand which operators/CRDs to focus on for MVP

**Tasks:**
- [x] **Document operator landscape** ✅ DONE
  - Listed all ~20 operators in environment
  - Identified CRD types, failure modes, status fields
  - Documented dependency patterns
  
- [x] **Prioritize for hackathon** ✅ DONE
  - Picked 2-3 operators for initial POC
  - Based on: High failure rate, clear status conditions, different patterns
  - Documented their CRD schemas
  
- [x] **Map dependencies** ✅ DONE
  - Identified cross-operator dependencies
  - Documented reference patterns (how CRs link to each other)
  
- [ ] **Design analyzer logic** - DEFERRED TO HACKATHON
  - Will design during hackathon when implementing custom analyzers

**Estimated Time:** 4-6 hours

---

### 6. Deployment Tracking Research

**Goal:** Figure out how to correlate Git commits with operator deployments

**Tasks:**
- [ ] **Investigate cluster deployment metadata**
  - Check operator pod labels for Git SHA
  - Check pod annotations for commit info
  - Check ConfigMap/Secrets for version data
  - Example: `kubectl get pod <operator-pod> -o yaml | grep -i git`
  
- [ ] **Review CI/CD pipeline**
  - How does Git main → cluster deployment work?
  - Where is version info stored?
  - Can you add labels/annotations if missing?
  
- [ ] **Test querying deployment history**
  - Get recent Deployment/StatefulSet changes
  - Match timestamps with Git commits
  - Verify you can link deployment → commit SHA → PR/commit URL

**Note:** Can be explored during hackathon if time limited

**Estimated Time:** 2-3 hours

---

## Nice-to-Have (If Time Allows)

### 7. Pre-Build Scaffolding (Optional)

**Goal:** Start hackathon with basic structure ready

**Tasks:**
- [ ] **Create Go project structure**
  - Repo layout: `cmd/`, `pkg/`, `internal/`
  - Modules: `analyzer/`, `teams/`, `correlator/`
  
- [ ] **Basic K8s client setup**
  - Initialize `client-go`
  - Test listing CRDs
  - Test dynamic client for custom resources
  
- [ ] **Teams webhook client**
  - Basic HTTP POST to Teams
  - Message formatting helpers
  
- [ ] **One prototype analyzer**
  - Implement 1 custom analyzer following K8sGPT pattern
  - Test with sample CRD

**Estimated Time:** 4-6 hours (only if well ahead of schedule)

---

### 8. Documentation Review

**Goal:** Understand related technologies

**Tasks:**
- [ ] **Kubernetes client-go tutorial**
  - Dynamic client usage
  - Watching resources
  - Informers and work queues
  
- [ ] **Teams adaptive cards**
  - Message formatting options
  - Interactive elements (buttons)
  - Best practices for notifications

**Estimated Time:** 2-3 hours

---

### 9. Risk Validation

**Goal:** Test assumptions that could derail hackathon

**Tasks:**
- [ ] **Scale test K8sGPT**
  - Create 1k+ sample CRDs in test cluster
  - Run K8sGPT analyze
  - Measure time, memory usage
  - Verify it doesn't choke on large result sets
  
- [ ] **LLM response time**
  - Test prompt with realistic cluster context
  - Measure latency
  - Check if timeouts needed
  
- [ ] **Network connectivity**
  - From cluster → LLM proxy
  - From cluster → Teams webhook
  - From cluster → Git API (for commit lookups)

**Estimated Time:** 2-3 hours

---

## Timeline

### 4 Weeks Before (This Week)
- [ ] Start K8sGPT research (#1)
- [ ] Contact LLM proxy team (#2)
- [ ] Request test cluster provisioning (#3) ⭐ START ASAP

### 3 Weeks Before
- [ ] Complete K8sGPT research (#1)
- [ ] Test LLM proxy integration (#2)
- [ ] Confirm test cluster access (#3)
- [ ] Teams integration setup (#4)

### 2 Weeks Before
- [ ] Deploy operators to test cluster (#3)
- [ ] CRD analysis & prioritization (#5)
- [ ] Deployment tracking research (#6)
- [ ] Dev environment setup (#7)

### 1 Week Before
- [ ] Create sample CRs in cluster (#3)
- [ ] Validate all integrations working
- [ ] Optional: Pre-build scaffolding (#8)
- [ ] Risk validation (#10)
- [ ] Review docs one last time

### Day Before Hackathon
- [ ] Final cluster check (operators healthy)
- [ ] Final integration tests (LLM, Teams)
- [ ] Clear calendar for hackathon week
- [ ] Review architecture docs
- [ ] Get good sleep! 😴

---

## Contacts to Establish

Build this list as you go:

- **LLM Proxy Team**: [Name, Email/Teams handle]
- **Cluster Admin** (if applicable): [Name, Contact]
- **IT/Security** (Teams permissions): [Name, Contact]
- **Operator Owners** (if questions arise): [Names, Contacts]
- **Hackathon Coordinator**: [Name, Contact]

---

## Blockers to Track

As you work through the checklist, document blockers here:

| Blocker | Owner | Status | Next Step |
|---------|-------|--------|-----------|
| Example: Waiting for cluster | ClusterOps | In Progress | Follow up 2026-04-08 |

---

## Success Criteria (Pre-Hackathon)

Before hackathon starts, you should have:
- ✅ K8sGPT installed and tested locally
- ✅ Internal LLM proxy integration validated
- ✅ Test cluster running with 2-3 operators deployed *(Gardener shoots created, admin access confirmed - operators pending)*
- ✅ Sample CRs created (healthy + failing)
- ✅ Teams webhook tested and working *(OAuth2-based, curl tested successfully, one-way notifications confirmed)*
- ✅ 2-3 operators analyzed and prioritized
- ✅ Go dev environment ready
- ✅ Clear understanding of K8sGPT analyzer pattern

If you have all of these, hackathon Day 1 will be smooth!

---

## References

- [[kubernetes-ai-tools-research|Tool Research]]
- [[Decision-K8sGPT-Extension|Decision Doc]]
- [[Architecture|System Architecture]]
- [[setup guide/Setup Guide|Gardener Setup Guide]] ⭐ NEW
- [K8sGPT Docs](https://docs.k8sgpt.ai)
- [K8sGPT GitHub](https://github.com/k8sgpt-ai/k8sgpt)
- [K8sGPT Operator](https://github.com/k8sgpt-ai/k8sgpt-operator)
