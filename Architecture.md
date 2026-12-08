# Architecture Design

## High-Level Overview

**Note:** We extend K8sGPT with custom analyzers and build a Teams Bridge service.

```
┌─────────────────────────────────────────┐
│   Kubernetes Cluster                    │
│                                         │
│  ┌────────────────────────────────┐    │
│  │  K8sGPT Operator               │    │
│  │  - Built-in analyzers          │    │
│  │  - Custom analyzers (ours)     │    │
│  │  - Continuous scanning         │    │
│  │  - Writes to Result CRDs       │    │
│  └────────────┬───────────────────┘    │
│               │                         │
│               ▼                         │
│  ┌────────────────────────────────┐    │
│  │  K8sGPT Result CRDs            │    │
│  │  (findings stored here)        │    │
│  └────────────┬───────────────────┘    │
│               │                         │
│               ▼                         │
│  ┌────────────────────────────────┐    │
│  │  Teams Bridge (our code)       │    │
│  │  - Watches Result CRDs         │    │
│  │  - Formats for Teams           │    │
│  │  - Deployment correlation      │    │
│  │  - Dependency mapping          │    │
│  │  - CLI interface               │    │
│  └────────────┬───────────────────┘    │
│               │                         │
│               ├─────────────────────────┼──→ Internal LLM Proxy
│               │                         │
│               └─────────────────────────┼──→ Git API (for commit lookup)
│                                         │
└───────────────┼─────────────────────────┘
                │ (outbound only)
                ▼
         ┌──────────────┐
         │    Teams     │
         └──────────────┘
```

**Two separate components:**
1. **K8sGPT Operator** (existing open source project, we extend with custom analyzers)
2. **Teams Bridge** (our custom Go service)

---

## Core Modules

### 1. Analyzer Module
**Responsibility**: Gather and parse cluster state

**Functions**:
- Query Kubernetes API for CRDs
- Parse CR status fields
- Detect status anomalies (FailingCreation, PendingCreation, etc.)
- Track resource counts and trends
- Build context for LLM processing

**Tech**:
- `client-go` library
- ServiceAccount with RBAC (read-only on CRDs)

---

### 2. Intelligence Module
**Responsibility**: AI-powered analysis

**Functions**:
- Send cluster context to LLM proxy
- Parse LLM responses
- Generate insights and recommendations
- Handle dependency analysis logic

**Prompting Strategy**:
- Structured context (resource counts, statuses, relationships)
- Specific questions ("Why is CR A failing?")
- Request actionable insights

**Tech**:
- REST client to org's LLM proxy
- Prompt engineering templates

---

### 3. Reporter Module
**Responsibility**: Format and deliver findings

**Functions**:
- Format daily reports (markdown/adaptive cards for Teams)
- Send real-time alerts
- Handle message threading/context
- Format query responses

**Output Formats**:
- Daily summary: Tables, bullet points, highlights (text)
- Alerts: Concise, actionable (text)
- Query responses: Natural language with structured data (text)
- **No UI elements, no buttons, text only**

**Tech**:
- Teams webhook client (text messages only)
- Message templating

---

### 4. Query Handler Module (Optional - If Ingress Available)
**Responsibility**: Parse natural language queries

**Note:** Only built if interactive Teams queries are implemented (requires ingress)

**Functions**:
- Receive messages from Teams webhook
- Parse user intent
- Route to appropriate analyzer function
- Return formatted responses

**Example Flow**:
```
User: "How many failed resources?"
→ Parse intent: count_by_status
→ Query K8s API: filter status != Created
→ Format response: "Currently 47 failed resources..."
→ Send to Teams
```

---

### 5. Correlator Module
**Responsibility**: Link deployments to failures

**Functions**:
- Track operator deployments (Git commits → cluster)
- Timestamp correlation (deployment time vs. failure spike)
- Generate deployment impact reports

**Data Sources** (TBD):
- Git commit history
- Kubernetes deployment events
- Operator pod labels/annotations
- CI/CD system webhooks

**Example Logic**:
```
Operator X deployed at 10:15 AM
20 new failures between 10:16-10:25 AM
→ Flag: "High probability deployment caused failures"
```

---

## Deployment Architecture

### Deployment Location: IN-CLUSTER

**Decision:** All components deployed inside the Kubernetes cluster (not external services)

**Benefits:**
- ✅ Direct K8s API access (no external auth complexity)
- ✅ Low latency
- ✅ Standard ServiceAccount RBAC (K8s native security)
- ✅ Same network as operators (can observe everything)
- ✅ Simpler deployment and maintenance
- ✅ No external infrastructure dependencies (except outbound Teams webhook)

**Architecture:**
```
┌─────────────────────────────────────────┐
│   Kubernetes Cluster                    │
│                                         │
│  ┌────────────────────────────────┐    │
│  │  K8sGPT Operator (in-cluster)  │    │
│  │  - Custom analyzers            │    │
│  │  - Continuous scanning         │    │
│  │  - Writes to K8sGPT CRDs       │    │
│  └────────────┬───────────────────┘    │
│               │                         │
│               ▼                         │
│  ┌────────────────────────────────┐    │
│  │  K8sGPT Result CRDs            │    │
│  └────────────┬───────────────────┘    │
│               │                         │
│               ▼                         │
│  ┌────────────────────────────────┐    │
│  │  Teams Bridge Service          │    │
│  │  - Watches K8sGPT Results      │    │
│  │  - Formats for Teams           │    │
│  │  - Sends notifications         │    │
│  └────────────┬───────────────────┘    │
└───────────────┼─────────────────────────┘
                │ (outbound only)
                ▼
         ┌──────────────┐
         │    Teams     │
         └──────────────┘
```

---

### Kubernetes Resources

**K8sGPT Operator** (provided by K8sGPT project):
- Deployment with custom analyzers
- ServiceAccount with RBAC (read-only on CRDs)
- Continuous monitoring and analysis

**Teams Bridge Service** (custom, to be built):
- Deployment: Go service container
- ServiceAccount with RBAC (read K8sGPT Result CRDs)
- Watches K8sGPT Result CRDs and formats for Teams

**CronJob** (optional):
- Triggers daily report generation
- Schedule: `0 8 * * *` (8 AM daily)
- Can be part of Teams Bridge or separate

**Service/Ingress** (optional, for interactive queries):
- Webhook endpoint for bidirectional Teams integration
- Only needed if supporting interactive queries from Teams

**ConfigMap**:
- LLM proxy endpoint
- Teams webhook URLs
- Operator-to-CRD mappings
- Alert thresholds

**Secret**:
- LLM proxy auth token
- Teams bot credentials (if needed)

---

## Data Flow Examples

### Daily Report Flow
```
1. CronJob triggers at 8 AM
2. Analyzer queries K8s API for all CRDs
3. Analyzer detects anomalies, counts by status
4. Intelligence module sends context to LLM
5. LLM returns summary with insights
6. Reporter formats as Teams message
7. Message sent to Teams channel
```

### Real-time Alert Flow
```
1. Continuous loop monitors CR statuses (every 30s)
2. Analyzer detects 50 new failures in 5 mins
3. Correlator checks recent deployments
4. Correlator finds deployment 10 mins ago
5. Intelligence generates alert context
6. Reporter sends urgent alert to Teams
```

### Query Flow
```
1. User asks in Teams: "Why is namespace X stuck?"
2. Query handler parses intent
3. Analyzer finds namespace CR, checks status
4. Analyzer finds dependencies (related CRs)
5. Intelligence explains root cause
6. Reporter sends response to user
```

---

## Tech Stack

### Language & Framework
- **Go**: Performance, K8s native tooling
- `client-go`: Kubernetes API client
- Standard library HTTP client for LLM proxy

### Teams Integration Options
1. **Bot Framework** (Microsoft Bot Framework SDK)
   - Full conversational features
   - More setup complexity
2. **Webhooks** (simpler approach)
   - Incoming webhooks for sending messages
   - Outgoing webhooks for receiving queries
   - Faster to prototype

**Decision**: TBD based on Teams integration requirements

### Storage
- **In-memory**: Current state, recent history
- **Optional**: Persistent storage for trend analysis (if time allows)

---

## Open Architecture Questions

1. **Teams integration**: Bot Framework vs. webhooks?
2. **LLM proxy**: API format (OpenAI-compatible? Custom?), auth mechanism
3. **Deployment tracking**: How to map Git commits → operator versions in cluster?
4. **Caching**: Should we cache K8s API queries? For how long?
5. **Concurrency**: How to handle multiple simultaneous Teams queries?
