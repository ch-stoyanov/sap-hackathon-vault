# Kubernetes AI-Powered Monitoring & Troubleshooting Tools - Comprehensive Research

**Research Date:** April 2026
**Purpose:** Evaluate existing tools for monitoring Kubernetes CRDs, operators, with AI-powered analysis and Teams integration

---

## Executive Summary

After comprehensive research, **no single tool fully meets all requirements** out-of-the-box. The closest solutions are:

1. **K8sGPT + K8sGPT Operator** - Best extensibility for CRDs, supports internal LLMs, lacks native Teams integration
2. **Robusta + HolmesGPT** - Strong alerting/investigation pipeline, Teams support, limited CRD extensibility
3. **Botkube** - Strong Teams integration and ChatOps, weak AI capabilities (OpenAI only)

**Recommendation:** **Extend K8sGPT** with custom analyzers and build a lightweight integration layer for Teams notifications.

---

## 1. K8sGPT

### What It Does
K8sGPT is a CNCF Sandbox project that scans Kubernetes clusters to diagnose and triage issues in plain English. It codifies SRE expertise into built-in analyzers and enriches findings with AI explanations.

**Core Capabilities:**
- Automated cluster analysis with 14+ built-in analyzers
- AI-powered explanation of problems and remediation suggestions
- Continuous monitoring via Kubernetes operator
- Integration with monitoring systems (Prometheus, Alertmanager)

### CRD Support
**Partial Support:**
- Built-in analyzers for some operator resources (OpenShift: ClusterServiceVersion, CatalogSource, Subscription, OperatorGroup, InstallPlan)
- **Extensible architecture** allows writing custom analyzers for any CRD
- Analyzer code pattern is straightforward (see deployment.go, pod.go examples)
- Custom analyzers can be registered and managed via CLI filters

**Verdict:** Can handle arbitrary CRDs but requires custom development for each operator type.

### AI Capabilities
**Excellent flexibility:**
- Supports 15+ LLM providers: OpenAI, Azure OpenAI, Google Gemini, Amazon Bedrock, Cohere, Anthropic, Hugging Face, IBM Watson, Google Vertex AI
- **Critical: Supports LocalAI and Ollama** for on-premises deployment
- **Supports custom REST backends** via `customrest` provider - can point to internal LLM proxy
- Backend configuration: `k8sgpt auth add --backend <provider> --baseurl <url>`
- Anonymization flag (`--anonymize`) masks sensitive data before sending to LLM
- Model selection: Can specify model per provider

**LLM Proxy Support:** YES - Can configure custom REST endpoints and base URLs.

### Chat Integration
**Limited:**
- Slack integration available (documented in tutorials)
- K8sGPT operator supports sinks: Slack, Mattermost, CloudEvents
- **NO native Teams integration**
- Results output as Kubernetes YAML manifests (K8sGPT CRD)
- Can be integrated with external tools for notification routing

**Verdict:** Requires custom integration work for Teams.

### Deployment Tracking
**No built-in capability:**
- Does not correlate Git commits or deployments with failures
- Can analyze events and detect timing patterns
- Would require external integration to track deployment events

### Extensibility
**Excellent:**
- Custom analyzers can be written following the analyzer interface pattern
- Filter system allows enabling/disabling analyzers
- Remote caching support (Azure Blob, S3, distributed cache)
- Operator CRD allows customizing scan interval, filters, backends
- Multi-cluster support via kubeconfig field in operator

**Example Analyzer Pattern:**
```go
type CustomAnalyzer struct {
    Client *kubernetes.Clientset
}

func (a *CustomAnalyzer) Analyze(config common.Config) ([]common.Result, error) {
    // List resources
    // Check conditions
    // Return results with failures
}
```

### Deployment Model
**Self-hosted:**
- CLI tool (Homebrew, RPM, DEB, APK packages)
- Kubernetes operator (in-cluster continuous monitoring)
- MCP server mode for Claude Desktop integration
- No SaaS offering (fully open source)

### License
**Apache 2.0** - Fully open source, permissive license

### Limitations for Our Use Case
1. **No Teams integration** - Requires custom notification bridge
2. **No deployment tracking** - Need external solution for Git/deploy correlation
3. **Custom analyzer development required** for each operator/CRD type
4. **Scale considerations:** No documented performance benchmarks for 20k+ resources
5. **No dependency tracking** between operators/resources
6. **Anomaly detection:** Basic failure detection, not ML-based anomaly detection

### Links
- GitHub: https://github.com/k8sgpt-ai/k8sgpt
- Operator: https://github.com/k8sgpt-ai/k8sgpt-operator
- Documentation: https://docs.k8sgpt.ai
- License: Apache 2.0

---

## 2. Botkube

### What It Does
Botkube is a ChatOps bot for monitoring and debugging Kubernetes clusters. It provides real-time notifications and allows executing commands directly from chat platforms.

**Core Capabilities:**
- Monitoring Kubernetes cluster events
- Executing kubectl, helm commands from chat
- Running automated actions via plugins
- Alert consolidation with AI insights
- Interactive notifications with action buttons

### CRD Support
**Limited documentation:**
- Can monitor Kubernetes events (which include CRD events)
- Source plugins can be configured to watch specific resources
- **No explicit CRD analyzer or custom resource intelligence**
- Relies on Kubernetes event stream rather than custom analysis logic

**Verdict:** Can receive CRD events but lacks deep CRD-specific analysis.

### AI Capabilities
**Limited and proprietary:**
- AI Assistant plugin uses **OpenAI GPT-4o only**
- No support for custom LLM backends or proxies
- AI features include:
  - Event analysis with "AI Help" button
  - Troubleshooting using kubectl commands, logs, events
  - Cluster scanning powered by Kubescape
  - Documentation-based Q&A
- **Cannot use internal LLM proxy** - OpenAI API key required

**Verdict:** NOT suitable for air-gapped or internal-LLM-only environments.

### Chat Integration
**Excellent:**
- **Microsoft Teams** - Full support with setup guide
- Slack - Advanced features (interactive, multi-cluster)
- Discord, Mattermost - Basic support
- Elasticsearch, Webhook - Sink-only (unidirectional)

**Teams Features:**
- Real-time notifications and alerts
- kubectl command execution from Teams
- AI-powered assistant in Teams threads
- Optimized for Azure Kubernetes Service (AKS)

**Verdict:** Best-in-class Teams integration among tools reviewed.

### Deployment Tracking
**No built-in capability:**
- Monitors events but doesn't correlate with Git/CI/CD
- Can integrate with external systems via webhooks

### Extensibility
**Good:**
- Custom source plugins (watch resources)
- Custom executor plugins (run commands)
- Plugin development in Go
- Template repository available for development
- Can integrate with third-party services

**Limitations:** Requires Go development, no simple configuration-based extension.

### Deployment Model
**Hybrid:**
- **Free tier:** Up to 5 nodes, 1,000 AI tokens, 4-hour retention
- **Team tier:** $10/node/month, 100,000 AI tokens, 90-day retention
- **Enterprise:** Custom pricing, custom AI tokens, custom retention
- Self-hosted via Helm charts
- Cloud-managed configuration available

**Note:** Pricing model in beta, subject to change.

### License
**MIT License** - Open source core

### Limitations for Our Use Case
1. **AI locked to OpenAI** - Cannot use internal LLM proxy (CRITICAL GAP)
2. **Limited CRD intelligence** - No custom resource analysis beyond events
3. **Cloud dependency** for AI features - Not suitable for air-gapped
4. **Cost scaling** with node count could be expensive at 20+ clusters
5. **No deployment correlation** - Missing Git/change tracking

### Links
- GitHub: https://github.com/kubeshop/botkube
- Documentation: https://docs.botkube.io
- Pricing: https://botkube.io/pricing
- License: MIT

---

## 3. Robusta / Holmes

### What It Does
Robusta is an AI-powered SRE agent that enriches Prometheus alerts and automates investigation. HolmesGPT is the underlying AI investigation engine.

**Core Capabilities:**
- Alert enrichment (pod logs, graphs, remediation suggestions)
- Smart alert grouping in Slack threads
- Auto-remediation rules for self-healing
- Advanced routing (team, namespace-based)
- Change tracking correlating alerts with infrastructure changes
- Root cause analysis via HolmesGPT

### CRD Support
**Limited explicit support:**
- Can monitor Kubernetes change tracking (includes CRD changes)
- "Monitor Large Clusters" guide indicates enterprise scale support
- Custom Resource Definition monitoring mentioned in docs
- Primarily focused on Prometheus alert enrichment (not direct CRD monitoring)

**Verdict:** Can track CRD changes and alert on them via Prometheus, but not direct CRD status analysis.

### AI Capabilities
**Strong with HolmesGPT integration:**

**HolmesGPT Features:**
- Multi-LLM support: OpenAI, Anthropic, Azure, Bedrock, Gemini
- Agentic loop for root cause analysis
- Queries observability data across sources
- Petabyte-scale data handling with filtering
- Memory-safe execution with automatic output budgeting

**Integration:**
- Fetches pod logs, events, resource status
- Integrates with Prometheus, Grafana, Datadog
- Bidirectional integration with AlertManager, PagerDuty, OpsGenie, Jira
- Kubernetes remediation via MCP protocol (optional)

**LLM Proxy Support:** YES - HolmesGPT supports multiple backends including custom endpoints.

### Chat Integration
**Excellent:**
- **Microsoft Teams** - Full support with webhook integration
- Slack, Discord, Telegram, PagerDuty, Jira, ServiceNow
- 20+ notification platforms supported
- Dynamic routing based on annotations
- Interactive chat for querying the AI agent

**Teams Features:**
- Webhook-based notifications
- Dynamic routing via resource annotations
- File attachment support (with Power Automate considerations)
- Platform redirect options

**Verdict:** Strong Teams integration with flexible routing.

### Deployment Tracking
**Yes - Built-in:**
- "Track Config Changes" feature
- Correlates alerts with infrastructure/application changes
- Kubernetes change tracking API
- Can identify when deployments coincide with failures

**Verdict:** This is a key differentiator - deployment correlation is built-in.

### Extensibility
**Excellent:**
- Custom Python actions (playbooks)
- Full access to pod data, logs, metrics
- Custom enrichment actions
- Built-in action categories: formatting, enrichment, remediation, change tracking
- Webhook integrations for external systems

**Example:**
```python
@action
def my_custom_action(event: PodEvent):
    pod = event.get_pod()
    logs = pod.get_logs()
    # Custom analysis
    send_to_slack(enriched_data)
```

### Deployment Model
**Flexible:**
- **Open Source:** Full Robusta Classic under MIT license
- **SaaS:** Free tier at platform.robusta.dev
- **Self-hosted:** Helm installation with CLI wizard
- **Hybrid:** Can use self-hosted with cloud UI

**Operator modes:**
- CLI-based investigations (HolmesGPT)
- Operator mode for 24/7 monitoring
- Works with any infrastructure (not just Kubernetes)

### License
**MIT License** (Robusta Classic)
**Apache 2.0** (HolmesGPT)

### Limitations for Our Use Case
1. **Alert-driven architecture** - Requires Prometheus/alert setup first
2. **Not designed for direct CRD monitoring** - Alerts on metrics, not CRD status
3. **Complex setup** - Requires Prometheus stack knowledge
4. **HolmesGPT separate installation** - Two tools to manage
5. **Scale considerations:** "Large clusters" mentioned but no specific metrics
6. **Python-based extensions** - May be barrier if team prefers Go

### Links
- Robusta GitHub: https://github.com/robusta-dev/robusta
- HolmesGPT GitHub: https://github.com/robusta-dev/holmesgpt
- Documentation: https://docs.robusta.dev
- Platform: https://platform.robusta.dev
- License: MIT (Robusta), Apache 2.0 (HolmesGPT)

---

## 4. Kubiya

### What It Does
Kubiya is an agentic engineering organization platform that turns business KPIs into execution with AI-driven planning, building, and operations.

**Core Capabilities:**
- Virtual engineering team structure
- Goal-setting with success metrics
- Approval workflows for deployments
- Knowledge index for tribal knowledge
- Production-ready distributed task infrastructure

### CRD Support
**Unknown:**
- No specific information about Kubernetes CRD monitoring
- Platform is broader than just Kubernetes (general DevOps automation)

### AI Capabilities
**Deterministic approach:**
- Emphasizes preventing AI hallucinations
- Agents follow strictly defined code paths
- Context-aware with real-time infrastructure graph
- No information about LLM provider flexibility

**Verdict:** Appears more focused on workflow automation than cluster monitoring.

### Chat Integration
**Unknown:**
- No specific information about Teams/Slack integration in available docs

### Deployment Tracking
**Possibly:**
- Context graph maintains infrastructure state
- Unclear if this includes Git/deployment correlation

### Extensibility
**Unknown:**
- "Define engineering teams as code" suggests programmability
- No details on plugin architecture

### Deployment Model
**Commercial SaaS:**
- Virtual private cloud deployment option
- RBAC and audit logging
- Trusted by Atlassian, Microsoft, Ford, Audi
- "Zero vendor lock-in" claim

### License
**Commercial/Proprietary**

### Limitations for Our Use Case
1. **Commercial SaaS** - May not meet air-gapped requirements
2. **Unclear Kubernetes focus** - Broader DevOps platform
3. **No documented CRD monitoring** - Not designed for this use case
4. **Insufficient technical details** - Would require sales engagement

### Links
- Website: https://www.kubiya.ai
- Recognized as Gartner "Cool Vendor"

---

## 5. kubectl-ai

### What It Does
kubectl-ai is a kubectl plugin that uses LLMs to generate and apply Kubernetes manifests from natural language prompts.

**Core Capabilities:**
- Generate YAML manifests from plain English
- Interactive workflow with review/reprompt/apply
- Pipe support for integration with other tools

### CRD Support
**Limited:**
- Can generate CRD instances if `--use-k8s-api` flag is used
- Requires OpenAI models with function calling (June 2023+)
- Can leverage cluster OpenAPI specs including CRDs
- **Does not monitor or analyze** - only generates manifests

**Verdict:** Not a monitoring tool - manifest generation only.

### AI Capabilities
**Basic LLM support:**
- OpenAI API (primary)
- Azure OpenAI Service
- API-compatible endpoints (AIKit, LocalAI)
- Configuration via environment variables

**Verdict:** Generation-focused, not analysis.

### Chat Integration
**None** - CLI tool only

### Deployment Tracking
**None**

### Extensibility
**Limited** - Fixed purpose tool

### Deployment Model
**Self-hosted CLI:**
- Homebrew, Krew, or direct binary
- No operator or service component

### License
**MIT License**

### Limitations for Our Use Case
1. **Not a monitoring tool** - Only generates manifests
2. **No cluster state awareness** - Cannot analyze existing resources
3. **No alerting or notifications** - Interactive CLI only
4. **Wrong use case** - This is for infrastructure-as-code generation

### Links
- GitHub: https://github.com/sozercan/kubectl-ai
- License: MIT

---

## 6. Additional Tools Evaluated

### Keptn
**Focus:** Deployment orchestration, lifecycle management, DORA metrics
**AI:** No AI capabilities mentioned
**CRD Support:** Tracks deployments but not general CRD monitoring
**Verdict:** Not suitable - focused on CI/CD orchestration, not monitoring

**Links:** https://keptn.sh

### Komodor
**Focus:** Autonomous AI SRE platform
**AI:** AI-powered troubleshooting
**Change Tracking:** Yes - deployment correlation
**Verdict:** Potentially strong candidate but appears to be commercial SaaS with limited public docs
**Gap:** Unable to evaluate self-hosted capability, LLM proxy support

**Links:** https://komodor.com

### Groundcover
**Focus:** eBPF-based observability platform
**AI:** LLM observability monitoring (monitoring OF LLMs, not powered by AI)
**Architecture:** BYOC (Bring Your Own Cloud) - runs in your VPC
**Verdict:** General observability, not AI-powered troubleshooting

**Links:** https://www.groundcover.com

### Kubescape
**Focus:** Security scanning and compliance
**AI:** MCP server integration for AI assistants to query scan results
**CRD Support:** Security-focused only
**Verdict:** Security-specific, not general monitoring

**Links:** https://github.com/kubescape/kubescape

### Tracetest
**Focus:** Trace-based testing using OpenTelemetry
**AI:** No AI capabilities
**Verdict:** Testing tool, not monitoring

**Links:** https://github.com/kubeshop/tracetest

### LitmusChaos
**Focus:** Chaos engineering platform
**AI:** No AI capabilities
**Verdict:** Chaos testing, not monitoring/troubleshooting

**Links:** https://github.com/litmuschaos/litmus

---

## Comparison Matrix

| Feature                   | K8sGPT                    | Botkube               | Robusta/Holmes        | Kubiya        |
| ------------------------- | ------------------------- | --------------------- | --------------------- | ------------- |
| **CRD Monitoring**        | Custom analyzers required | Event-based only      | Alert-based           | Unknown       |
| **AI Analysis**           | Excellent (15+ LLMs)      | Limited (OpenAI only) | Excellent (HolmesGPT) | Unknown       |
| **Internal LLM Proxy**    | ✅ Yes                     | ❌ No                  | ✅ Yes                 | ❌ Unknown     |
| **Teams Integration**     | ❌ No                      | ✅ Yes                 | ✅ Yes                 | ❌ Unknown     |
| **Deployment Tracking**   | ❌ No                      | ❌ No                  | ✅ Yes                 | ? Possibly    |
| **Extensibility**         | ✅ Excellent               | ✅ Good                | ✅ Excellent           | ? Unknown     |
| **Self-Hosted**           | ✅ Yes                     | ✅ Yes                 | ✅ Yes                 | ⚠️ VPC option |
| **License**               | Apache 2.0                | MIT                   | MIT/Apache 2.0        | Commercial    |
| **Air-Gap Capable**       | ✅ Yes                     | ❌ No (AI)             | ✅ Yes                 | ❌ Unknown     |
| **Read-Only**             | ✅ Yes                     | ✅ Configurable        | ✅ Configurable        | ❌ Unknown     |
| **20k+ Resources**        | ? Unknown                 | ⚠️ Cost scales        | ? Unknown             | ❌ Unknown     |
| **Operator Dependencies** | ❌ No                      | ❌ No                  | ⚠️ Via metrics        | ❌ Unknown     |
| **Anomaly Detection**     | ❌ Rule-based only         | ⚠️ AI limited         | ⚠️ Alert-based        | ❌ Unknown     |

---

## Gap Analysis

### Requirements Met By Existing Tools
1. ✅ **AI-powered analysis** - K8sGPT, Robusta/Holmes
2. ✅ **Teams integration** - Botkube, Robusta
3. ✅ **Self-hosted** - K8sGPT, Botkube, Robusta
4. ✅ **Internal LLM proxy** - K8sGPT, HolmesGPT
5. ✅ **Extensibility** - K8sGPT, Robusta
6. ✅ **Read-only operations** - All can be configured read-only

### Requirements NOT Fully Met
1. ❌ **CRD/Operator monitoring out-of-box** - All require custom development
2. ❌ **Dependency tracking** - No tool understands operator dependencies
3. ❌ **Anomaly detection** - Rule-based only, not ML-based pattern detection
4. ❌ **Deployment correlation + CRD + AI + Teams** - No single tool has all four
5. ❌ **Scale testing at 20k+ resources** - No documented benchmarks
6. ❌ **Operator-aware intelligence** - Understanding 20+ different operator patterns

---

## Recommendations

### Option 1: Extend K8sGPT (RECOMMENDED)
**Approach:** Build on K8sGPT's solid foundation

**Why K8sGPT:**
- Best AI flexibility (supports internal LLM proxy)
- Apache 2.0 license (permissive)
- Proven architecture with custom analyzer support
- Active CNCF project with community
- Operator mode for continuous monitoring

**Required Development:**
1. **Custom analyzers for each operator** (20+ operators)
   - Pattern: Follow deployment.go/pod.go examples
   - Implement operator-specific health checks
   - Extract status conditions, dependencies
   
2. **Dependency tracker module**
   - Parse operator CRDs for dependencies
   - Build resource relationship graph
   - Track cross-operator dependencies
   
3. **Teams notification bridge**
   - Watch K8sGPT CRD results
   - Format for Teams adaptive cards
   - Send via webhook to Teams channels
   - Support interactive buttons
   
4. **Deployment tracking integration**
   - Watch Deployment/StatefulSet changes
   - Correlate with Git SHA (via annotations)
   - Link failures to recent deployments
   - Query Git API for commit details
   
5. **Anomaly detection layer**
   - Time-series storage of CRD metrics
   - ML-based pattern detection
   - Feed anomalies to K8sGPT for AI analysis

**Estimated Effort:** 4-6 weeks for MVP
- Week 1-2: 5-10 custom analyzers
- Week 2-3: Teams bridge + deployment tracking
- Week 3-4: Dependency mapping
- Week 4-6: Anomaly detection + testing

**Pros:**
- Leverage proven, maintained open source
- Full control over extensions
- Air-gap compatible
- Internal LLM proxy support
- Can contribute analyzers back to community

**Cons:**
- Initial development investment
- Need to maintain custom analyzers
- Teams integration requires bridge service

### Option 2: Combine Robusta + K8sGPT
**Approach:** Use Robusta for alerting/Teams, K8sGPT for deep analysis

**Architecture:**
- Robusta monitors Prometheus alerts + change tracking
- Robusta enriches alerts and sends to Teams
- K8sGPT runs periodic deep scans for CRD issues
- Custom integration layer coordinates both

**Required Development:**
1. K8sGPT custom analyzers (same as Option 1)
2. Robusta playbooks for CRD metrics
3. Integration service to coordinate tools
4. Unified UI/dashboard

**Estimated Effort:** 6-8 weeks

**Pros:**
- Deployment tracking built-in (Robusta)
- Teams integration built-in (Robusta)
- Best-of-breed for different concerns

**Cons:**
- Two tools to maintain
- More complex architecture
- Requires Prometheus setup
- Higher operational overhead

### Option 3: Build Custom Solution
**Approach:** Build from scratch using k8s client-go + LLM SDK

**Architecture:**
- Custom Kubernetes controller
- Watch all CRDs and built-in resources
- Analyze with internal LLM via API
- Send notifications to Teams
- Store history in time-series DB

**Required Development:**
1. Kubernetes controller framework
2. CRD analysis logic for 20+ operators
3. LLM integration layer
4. Dependency graph builder
5. Anomaly detection engine
6. Teams notification service
7. Web UI/dashboard
8. Metrics and alerting

**Estimated Effort:** 12-16 weeks for MVP

**Pros:**
- Perfect fit for requirements
- Full control
- Optimized for your operators

**Cons:**
- Significant development investment
- Ongoing maintenance burden
- Reinventing wheel (K8s analysis patterns)
- No community support
- Slower time to value

---

## Final Recommendation

**EXTEND K8SGPT (Option 1)**

**Rationale:**
1. **Time to value:** 4-6 weeks vs 12-16 weeks custom build
2. **Risk mitigation:** Building on proven, maintained project
3. **Community:** CNCF backing, active development
4. **Flexibility:** Internal LLM proxy + air-gap support
5. **License:** Apache 2.0 allows commercial use and modifications
6. **Extensibility:** Clean analyzer pattern for 20+ operators
7. **Scalability:** Operator architecture designed for production

**Implementation Roadmap:**

**Phase 1 (Weeks 1-2): Core Analyzers**
- Implement 5 highest-priority operator analyzers
- Set up k8sgpt-operator in staging cluster
- Configure internal LLM proxy backend
- Basic testing with 1k resources

**Phase 2 (Weeks 2-3): Integration**
- Build Teams notification bridge service
- Implement deployment tracking (Git SHA correlation)
- Set up result storage and history
- Test with 5k resources

**Phase 3 (Weeks 3-4): Intelligence**
- Build dependency mapping system
- Implement remaining 15 operator analyzers
- Add correlation logic for failures
- Test with 10k resources

**Phase 4 (Weeks 4-6): Production**
- Anomaly detection (time-series + ML)
- Performance optimization for 20k+ resources
- Dashboard for insights
- Full production rollout

**Success Metrics:**
- Time to detect operator failure: < 2 minutes
- False positive rate: < 10%
- LLM analysis accuracy: > 80% actionable insights
- Teams notification latency: < 30 seconds
- Support for all 20 operators

**Fallback Plan:**
If K8sGPT performance issues emerge at scale, switch to Option 2 (hybrid approach) or optimize custom analyzers to be more selective.

---

## Additional Considerations

### Security
- All tools support RBAC for read-only access
- K8sGPT anonymization flag protects sensitive data
- Internal LLM keeps data within network boundary
- Audit logging for all AI queries

### Cost
- K8sGPT: Free (open source)
- Development: 4-6 weeks engineering time
- Infrastructure: Minimal (operator runs in-cluster)
- LLM costs: Internal proxy (existing cost)

### Maintenance
- K8sGPT updates: Follow upstream releases
- Custom analyzers: Maintain as operators evolve
- Teams bridge: Minimal maintenance (stable API)
- Community: Can contribute analyzers upstream

### Alternatives if K8sGPT Fails
1. HolmesGPT standalone (Apache 2.0, good AI, but CLI-focused)
2. Build on Kubebuilder framework (more work but full control)
3. Commercial tools (Komodor, Dynatrace) if budget available

---

## References & Links

### Primary Tools
- K8sGPT: https://github.com/k8sgpt-ai/k8sgpt
- K8sGPT Operator: https://github.com/k8sgpt-ai/k8sgpt-operator
- K8sGPT Docs: https://docs.k8sgpt.ai
- Botkube: https://github.com/kubeshop/botkube
- Botkube Docs: https://docs.botkube.io
- Robusta: https://github.com/robusta-dev/robusta
- HolmesGPT: https://github.com/robusta-dev/holmesgpt
- Robusta Docs: https://docs.robusta.dev

### Additional Tools
- kubectl-ai: https://github.com/sozercan/kubectl-ai
- Keptn: https://keptn.sh
- Kubescape: https://github.com/kubescape/kubescape
- LitmusChaos: https://github.com/litmuschaos/litmus
- Tracetest: https://github.com/kubeshop/tracetest

### Commercial Tools (Evaluated but Limited Info)
- Kubiya: https://www.kubiya.ai
- Komodor: https://komodor.com
- Groundcover: https://www.groundcover.com
- Sysdig: https://sysdig.com

---

## Appendix: K8sGPT Custom Analyzer Example

```go
// Example: Kafka operator analyzer for K8sGPT
package analyzer

import (
    "context"
    "fmt"
    
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/apimachinery/pkg/runtime/schema"
)

type KafkaAnalyzer struct {
    Client *kubernetes.Clientset
    Dynamic dynamic.Interface
}

func (k *KafkaAnalyzer) Analyze(config common.Config) ([]common.Result, error) {
    var results []common.Result
    
    // Define Kafka CRD GroupVersionResource
    kafkaGVR := schema.GroupVersionResource{
        Group:    "kafka.strimzi.io",
        Version:  "v1beta2",
        Resource: "kafkas",
    }
    
    // List all Kafka resources
    kafkaList, err := k.Dynamic.Resource(kafkaGVR).Namespace("").List(context.Background(), metav1.ListOptions{})
    if err != nil {
        return nil, err
    }
    
    for _, kafka := range kafkaList.Items {
        // Extract status conditions
        status := kafka.Object["status"].(map[string]interface{})
        conditions := status["conditions"].([]interface{})
        
        for _, cond := range conditions {
            condition := cond.(map[string]interface{})
            condType := condition["type"].(string)
            condStatus := condition["status"].(string)
            
            // Check for failure conditions
            if condType == "Ready" && condStatus != "True" {
                message := condition["message"].(string)
                
                results = append(results, common.Result{
                    Kind:      "Kafka",
                    Name:      kafka.GetName(),
                    Namespace: kafka.GetNamespace(),
                    Error: []common.Failure{
                        {
                            Text:      fmt.Sprintf("Kafka cluster not ready: %s", message),
                            Sensitive: []common.Sensitive{
                                {Unmasked: kafka.GetName()},
                                {Unmasked: kafka.GetNamespace()},
                            },
                        },
                    },
                })
            }
            
            // Check for degraded performance
            if condType == "Warning" && condStatus == "True" {
                message := condition["message"].(string)
                
                results = append(results, common.Result{
                    Kind:      "Kafka",
                    Name:      kafka.GetName(),
                    Namespace: kafka.GetNamespace(),
                    Error: []common.Failure{
                        {
                            Text:      fmt.Sprintf("Kafka cluster warning: %s", message),
                            Sensitive: []common.Sensitive{
                                {Unmasked: kafka.GetName()},
                                {Unmasked: kafka.GetNamespace()},
                            },
                        },
                    },
                })
            }
        }
        
        // Check for version compatibility
        kafkaVersion := status["kafkaVersion"].(string)
        if kafkaVersion != config.ExpectedKafkaVersion {
            results = append(results, common.Result{
                Kind:      "Kafka",
                Name:      kafka.GetName(),
                Namespace: kafka.GetNamespace(),
                Error: []common.Failure{
                    {
                        Text: fmt.Sprintf("Kafka version mismatch: expected %s, got %s", 
                            config.ExpectedKafkaVersion, kafkaVersion),
                        Sensitive: []common.Sensitive{
                            {Unmasked: kafka.GetName()},
                        },
                    },
                },
            })
        }
    }
    
    return results, nil
}

func (k *KafkaAnalyzer) GetName() string {
    return "Kafka"
}
```

**Pattern can be replicated for:**
- Strimzi Kafka operator
- ArgoCD applications
- Cert-manager certificates
- Prometheus operators
- Elasticsearch clusters
- PostgreSQL operators
- Redis operators
- And all other 20+ operators in your environment

Each analyzer checks operator-specific health indicators, status conditions, and known failure patterns.
