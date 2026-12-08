# MCP Integration Opportunities

**Discovery Date:** 2026-04-01  
**Status:** To Investigate

---

## Overview

Some services in the platform have MCP (Model Context Protocol) servers. This could significantly simplify the DoD-Assistant architecture by leveraging existing integrations.

---

## What is MCP?

Model Context Protocol is Anthropic's standard for connecting AI systems to data sources and tools. An MCP server exposes:
- **Resources** - Data that can be read (files, API responses, database queries)
- **Tools** - Actions that can be executed (API calls, database writes, deployments)
- **Prompts** - Pre-built prompt templates

**Key benefit:** Standardized interface for AI assistants to interact with services.

---

## Potential Use Cases for DoD-Assistant

### 1. Kubernetes Cluster Access via MCP

**If a K8s MCP server exists:**
- Could query cluster state through MCP instead of direct `client-go`
- Might have pre-built tools for common operations:
  - "List failing CRDs"
  - "Get resource status"
  - "Describe dependencies"
- LLM integration could be simplified (MCP → LLM → MCP response)

**Architecture Impact:**
```
DoD-Assistant → MCP Client → K8s MCP Server → Cluster
```
Instead of:
```
DoD-Assistant → client-go → Cluster
```

**Questions:**
- Does a K8s MCP server exist in your org?
- What tools/resources does it expose?
- Is it read-only or can it execute commands?
- Scale: Can it handle 20k resources efficiently?

---

### 2. Git/Deployment Tracking via MCP

**If Git/CI-CD has MCP server:**
- Could query deployment history: "What deployments happened in last 1 hour?"
- Could link commit SHA → PR details
- Could correlate deployments with failures automatically

**Architecture Impact:**
Solves deployment correlation problem without custom Git API integration!

**Questions:**
- Does your Git/CI-CD system have MCP server?
- Can it query deployment history?
- Can it link commits to deployed versions in cluster?

---

### 3. External Service APIs via MCP

**If operators call external services (SonarQube example) via MCP:**
- Could test external API connectivity through MCP
- Could diagnose permission issues
- Could validate configurations

**Example:**
- Operator fails calling SonarQube
- DoD-Assistant uses SonarQube MCP server to test same API call
- Reports: "SonarQube API returned 403, likely permission issue"

**Questions:**
- Which external services have MCP servers?
- Are they available from cluster network?

---

### 4. LLM Proxy via MCP

**If your internal LLM proxy exposes MCP server:**
- Might be the *intended* way to interact with it (instead of raw REST API)
- Could simplify LLM integration
- Might have built-in features:
  - Prompt templates
  - Context management
  - Rate limiting handled automatically

**Architecture Impact:**
```
K8sGPT → MCP Client → LLM MCP Server → Internal LLM
```

**Questions:**
- Does LLM proxy team expose MCP server?
- Is this the recommended integration method?
- What tools/prompts does it provide?

---

### 5. Observability (Prometheus/Grafana) via MCP

**If monitoring stack has MCP server:**
- Could query metrics: "Get operator reconciliation times"
- Could fetch alerts: "What alerts fired in last hour?"
- Could correlate metrics with CRD failures

**Architecture Impact:**
Enriches failure analysis with performance metrics without custom Prometheus queries.

**Questions:**
- Does Prometheus/Grafana expose MCP?
- What metrics are available?

---

## Architectural Benefits of MCP

### Advantages
1. **Standardized interfaces** - No custom API clients for each service
2. **LLM-native** - Designed for AI assistant interactions
3. **Maintained by service teams** - They handle API changes, not you
4. **Discoverability** - MCP servers advertise their capabilities
5. **Security** - Authentication/authorization handled by MCP server
6. **Rate limiting** - Built into MCP protocol

### Considerations
1. **Learning curve** - Need to understand MCP protocol
2. **Availability** - Not all services may have MCP servers yet
3. **Performance** - Extra abstraction layer (minimal, but exists)
4. **Network** - MCP servers must be accessible from cluster

---

## Updated Architecture (If MCP Available)

### Current Plan
```
┌─────────────────────────────────────┐
│  Teams Bot (Webhook)                │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   DoD-Assistant Service (Go)        │
│   - Analyzer: client-go + CRD logic│
│   - Intelligence: REST → LLM proxy │
│   - Correlator: Git API calls      │
└──────────────┬──────────────────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
┌───▼───┐  ┌──▼──────┐  ┌▼─────────┐
│ K8s   │  │ LLM     │  │ Git      │
│ API   │  │ Proxy   │  │ API      │
└───────┘  └─────────┘  └──────────┘
```

### With MCP Integration
```
┌─────────────────────────────────────┐
│  Teams Bot (Webhook)                │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   DoD-Assistant Service (Go)        │
│   - MCP Client (universal)          │
│   - Orchestration logic only        │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│         MCP Servers                  │
│  ┌──────┬────────┬────────┬──────┐  │
│  │ K8s  │  LLM   │  Git   │ Prom │  │
│  │ MCP  │  MCP   │  MCP   │ MCP  │  │
│  └──────┴────────┴────────┴──────┘  │
└─────────────────────────────────────┘
```

**Simplification:**
- No custom `client-go` code
- No custom Git API client
- No custom LLM REST client
- DoD-Assistant focuses on orchestration and analysis logic
- MCP handles all service interactions

---

## Investigation Plan

### Tasks to Complete (Pre-Hackathon)

**1. Discover Available MCP Servers**
- [ ] Survey platform teams: "Which services expose MCP servers?"
- [ ] Document MCP server endpoints and capabilities
- [ ] Get access credentials/tokens

**2. For Each MCP Server, Determine:**
- [ ] What resources can be read?
- [ ] What tools/actions can be executed?
- [ ] What prompts are available?
- [ ] Authentication method?
- [ ] Network accessibility from cluster?
- [ ] Performance characteristics?

**3. Priority MCP Servers to Investigate:**
- [ ] **Kubernetes cluster** - Critical for CRD monitoring
- [ ] **LLM proxy** - May be preferred integration method
- [ ] **Git/CI-CD** - For deployment correlation
- [ ] **Monitoring (Prometheus/Grafana)** - For metrics enrichment
- [ ] **External services** (SonarQube, etc.) - For connectivity testing

**4. Test MCP Integration**
- [ ] Install MCP client library (Go: check if exists, Python: `mcp` package)
- [ ] Connect to one MCP server
- [ ] List available resources/tools
- [ ] Execute test query/tool
- [ ] Measure latency

**5. Update Architecture Decision**
- [ ] If MCP widely available → Use MCP-first approach
- [ ] If MCP limited → Hybrid (MCP where available, direct APIs otherwise)
- [ ] If MCP unavailable → Stick with current plan (direct APIs)

---

## Integration with K8sGPT Decision

**Two possible approaches:**

### Option A: K8sGPT + MCP Hybrid
- Use K8sGPT for CRD analysis (proven analyzer framework)
- Use MCP for service interactions (LLM, Git, external APIs)
- K8sGPT's custom analyzers call MCP tools when needed

**Pros:**
- Best of both worlds
- K8sGPT handles complex CRD analysis patterns
- MCP handles service integration complexity

**Cons:**
- Two integration patterns to maintain

### Option B: Pure MCP (If K8s MCP Server Exists)
- Skip K8sGPT entirely
- Build DoD-Assistant as MCP orchestrator
- All cluster access through K8s MCP server
- All LLM access through LLM MCP server

**Pros:**
- Single integration pattern (MCP only)
- Potentially simpler architecture
- Service teams maintain MCP servers

**Cons:**
- K8s MCP server must support all CRD types
- May need to contribute tools to MCP servers
- Less proven than K8sGPT for this use case

---

## Questions for Platform Teams

**To LLM Proxy Team:**
- Does the LLM proxy expose an MCP server?
- Is MCP the recommended integration method?
- What tools/prompts are available?

**To Platform/Infra Team:**
- Is there a Kubernetes MCP server for our clusters?
- What resources/tools does it expose?
- Can it handle custom CRD queries?

**To CI/CD Team:**
- Does our CI/CD system have an MCP server?
- Can it provide deployment history and Git correlation?

**To Service Teams:**
- Which external services (SonarQube, etc.) have MCP servers?
- How do operators currently call these services?

---

## Recommendation

**1. Investigate MCP Availability (Week -4 to -3)**
- Survey teams ASAP
- Identify what MCP servers exist
- Test connectivity and capabilities

**2. Make Architecture Decision (Week -3)**
- **If K8s MCP + LLM MCP exist:** Consider Option B (pure MCP)
- **If only LLM MCP exists:** Use Option A (K8sGPT + MCP for LLM)
- **If no MCP servers:** Stick with original plan (K8sGPT + REST APIs)

**3. Update Design (Week -2)**
- Revise architecture docs based on MCP availability
- Update hackathon plan accordingly

---

## Potential Impact on Hackathon Timeline

**If MCP widely available:**
- Could **speed up development** (less custom integration code)
- Could **increase reliability** (service teams maintain MCP servers)
- BUT: Need to learn MCP protocol first (add learning curve)

**If MCP limited/unavailable:**
- No change to current plan
- Still valuable to know for future iterations

---

## References

- MCP Specification: https://spec.modelcontextprotocol.io/
- MCP Go SDK: (check if exists, may need to use Python SDK via subprocess)
- [[Decision-K8sGPT-Extension|Current Architecture Decision]]
- [[Architecture|System Architecture]]

---

## Next Steps

1. **Add to pre-hackathon checklist:** MCP discovery tasks
2. **Schedule meetings:** LLM proxy team, platform team, CI/CD team
3. **Test MCP client:** Install SDK and try connecting to known MCP server
4. **Update architecture:** Once MCP landscape is clear

**Timeline:** Investigate Week -4 to -3, decide by Week -3 at latest.
