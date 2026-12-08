# Decision: Extend K8sGPT for DoD-Assistant

**Date:** 2026-04-01  
**Status:** Recommended Approach

---

## Decision Summary

**We will extend K8sGPT rather than build from scratch.**

K8sGPT is a CNCF Sandbox project (Apache 2.0 license) that provides 70% of our requirements out-of-the-box. We will add:
1. Custom analyzers for our 20+ operators
2. Teams notification bridge service  
3. Deployment correlation module
4. Dependency mapping system

**Estimated effort:** Hackathon: 5 work days (1 week) for POC on test cluster.

---

## Why Not Existing Tools?

### Tools Evaluated
See [[kubernetes-ai-tools-research|Full Research Report]] for details on 10+ tools evaluated.

**Top 3 candidates:**
1. **K8sGPT** - Best AI flexibility, extensible, but needs Teams integration
2. **Botkube** - Best Teams integration, but locked to OpenAI (❌ deal-breaker)
3. **Robusta/Holmes** - Good overall, but alert-based architecture not ideal for direct CRD monitoring

### Gap Analysis

| Requirement | K8sGPT | Botkube | Robusta | Build Custom |
|-------------|--------|---------|---------|--------------|
| Internal LLM Proxy | ✅ Yes | ❌ No | ✅ Yes | ✅ Yes |
| CRD Monitoring | ⚠️ Custom | ❌ Events only | ⚠️ Alert-based | ✅ Yes |
| Teams Integration | ❌ Need bridge | ✅ Yes | ✅ Yes | ⚠️ Build it |
| Deployment Tracking | ❌ Build it | ❌ No | ✅ Yes | ⚠️ Build it |
| Dependency Analysis | ❌ Build it | ❌ No | ❌ No | ⚠️ Build it |
| Time to MVP | 4-6 weeks | ❌ Blocked | 6-8 weeks | 12-16 weeks |

**Conclusion:** No tool has all requirements. K8sGPT is closest match with best extensibility story.

---

## Why K8sGPT?

### Strengths
1. **LLM Flexibility** - Supports 15+ providers + custom REST endpoints (our internal proxy)
2. **Apache 2.0 License** - Fully permissive, can modify and deploy internally
3. **CNCF Backing** - Active community, ongoing maintenance, not abandoned
4. **Extensibility by Design** - Custom analyzer pattern is the intended use case
5. **Operator Mode** - Production-ready Kubernetes operator for continuous monitoring
6. **Air-gap Capable** - Works with LocalAI/Ollama for disconnected environments
7. **Proven Scale** - Used in production by multiple organizations

### What We Need to Add
1. **Custom Analyzers** (20+ operators)
   - Pattern: Follow existing analyzer examples (Pod, Deployment, StatefulSet)
   - Each analyzer checks operator-specific CRD status conditions
   - Example code provided in research doc
   
2. **Teams Notification Bridge** (deployed in-cluster)
   - Lightweight service watches K8sGPT result CRDs
   - Formats findings as text for Teams
   - Sends via webhook to Teams channels
   - ~200-300 lines of Go code
   - Deployed as Kubernetes Deployment in same cluster
   
3. **Deployment Tracking**
   - Watch Deployment/StatefulSet changes
   - Parse Git SHA from pod annotations/labels
   - Correlate failure spikes with recent deployments
   - Link to Git commits/PRs
   
4. **Dependency Mapping**
   - Parse CRD specs to detect cross-references
   - Build resource dependency graph
   - When CR fails, check dependencies
   - Feed context to LLM for root cause analysis

---

## Hackathon POC Scope

### Goal
Prove K8sGPT can be extended to solve our problem with minimal effort.

### Week 1 Deliverables
1. **K8sGPT Deployed** - Operator running in test cluster with internal LLM proxy
2. **2-3 Custom Analyzers** - For highest-priority operator CRDs
3. **Teams Bridge** - Basic notification service sending K8sGPT results to Teams
4. **Demo** - Live demo showing: CRD failure → K8sGPT analysis → Teams alert

### Success Criteria
- ✅ K8sGPT detects custom CRD failures
- ✅ Internal LLM proxy generates insights
- ✅ Teams receives formatted notifications
- ✅ Latency < 2 minutes from failure to alert
- ✅ No false positives in test scenarios

---

## Implementation Plan (Post-Hackathon)

**Note:** Production implementation timeline TBD. Focus for hackathon is POC on test cluster.

---

## Risk Mitigation

### Risk: K8sGPT Doesn't Scale to 20k Resources
**Mitigation:**
- Test early in Phase 1 with realistic load
- K8sGPT has filter system to scope analysis
- Can run multiple operators for different CRD groups
- Fallback: Optimize custom analyzers to be selective

### Risk: Internal LLM Proxy Integration Issues
**Mitigation:**
- K8sGPT supports custom REST endpoints (documented)
- Test in Week -3 of prep timeline
- Fallback: LocalAI/Ollama as alternative

### Risk: Custom Analyzer Maintenance Burden
**Mitigation:**
- Analyzer pattern is simple (~100 lines per operator)
- Can contribute generic analyzers back to K8sGPT community
- Team already maintains operators, analyzers are lightweight addition

---

## Why Not Build From Scratch?

### Time Investment
- Custom build: 12-16 weeks
- K8sGPT extension: 4-6 weeks
- **Savings:** 8-10 weeks engineering time

### Risk
- Custom build = reinventing wheel (K8s analysis patterns, LLM integration, operator architecture)
- K8sGPT = proven, maintained, community-supported
- Bugs in custom code vs. leveraging battle-tested framework

### Maintenance
- Custom build = full ownership of complex system
- K8sGPT extension = upstream updates + small custom layer
- Lower long-term maintenance burden

---

## Alternatives Considered

### Option 2: Combine Robusta + K8sGPT
**Pros:**
- Robusta has deployment tracking built-in
- Robusta has Teams integration

**Cons:**
- Two tools to maintain
- Robusta is alert-based (requires Prometheus setup)
- More complex architecture
- 6-8 weeks vs. 4-6 weeks

**Decision:** Keep it simple for hackathon, revisit if K8sGPT extension proves insufficient

### Option 3: Wait for Commercial Tool
**Pros:**
- Zero development effort
- Vendor support

**Cons:**
- Unknown timeline for tool that meets all requirements
- Likely won't support internal LLM proxy (vendor lock-in)
- Cost scaling with 20+ operators, 20k resources
- No control over roadmap for operator-specific features

**Decision:** Build on open source foundation, maintain control

---

## References

- [[kubernetes-ai-tools-research|Full Tool Research Report]]
- [[Architecture|DoD-Assistant Architecture]]
- [K8sGPT GitHub](https://github.com/k8sgpt-ai/k8sgpt)
- [K8sGPT Operator](https://github.com/k8sgpt-ai/k8sgpt-operator)
- [K8sGPT Documentation](https://docs.k8sgpt.ai)

---

## Stakeholder Communication

**For Leadership:**
> "We evaluated 10+ tools including CNCF and commercial options. No single tool supports our internal LLM proxy, custom CRDs, and Teams integration. K8sGPT (CNCF Sandbox, Apache 2.0) provides the best foundation - it's designed for exactly this kind of extension. We're adding only what's missing for our operators, not reinventing the wheel. ETA: 4-6 weeks vs. 12+ weeks for custom build."

**For Engineering:**
> "K8sGPT has a clean analyzer pattern (~100 lines per operator) and supports our internal LLM proxy. We'll build a lightweight Teams bridge service and add deployment correlation. The operator architecture handles production scale, and we can contribute generic analyzers upstream."

**For Security:**
> "K8sGPT is CNCF Sandbox (trusted supply chain), Apache 2.0 licensed. Supports internal LLM proxy (no external API calls), air-gap deployment, and read-only RBAC. We control all extensions and can audit the entire codebase."
