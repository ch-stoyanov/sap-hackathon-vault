---
marp: true
theme: default
paginate: true
style: |
  section {
    padding: 60px 70px;
  }
  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
---

<!-- _class: lead -->
<!-- _paginate: false -->

# OperatorGPT 🚀
## The DoD Assistant
### AI-Powered Kubernetes Operations Reporter

**From Unhelpful Errors to Actionable Answers**

Hyperthon 2026

---

# The Problem: Before OperatorGPT

![bg right:45% width:100%](before-screenshot.png)

**Unhelpful K8sGPT Errors:**
- ❌ "Field missing"
- ❌ "Status: FailingCreation"
- ❌ No WHY, no HOW to fix

**Normal metrics work, but...**
- ✅ Show WHAT is failing
- ❌ **Not sufficient for troubleshooting**

---

# Industry Context: The 2026 Token Shortage

**AI Infrastructure at Capacity:**
- Major providers announcing compute allocation limits
- API rate limits tightening across the industry
- Token costs rising 30-40% year-over-year

**Impact on Operations:**
- Loading full documentation at runtime becoming unsustainable
- Real-time analysis systems facing cost/availability pressure
- Organizations forced to optimize or scale back AI tooling

**Implication:** Solutions that minimize runtime token usage are no longer optional.

&nbsp;

---

# The Pain Points

- 🏢 **20+ operators** in production

- 🔥 **1000s+ of custom resources** to monitor

- 👥 **DoD team overwhelmed** with manual troubleshooting

- 📊 **LLM analysis requires context** - high token usage for each query

&nbsp;

---

# System Architecture

<div style="text-align: center; margin-bottom: 80px;">

![width:85%](architecture-diagram.svg)

</div>

&nbsp;

---

# Our Innovation: Smart Analyzers

<div class="columns">
<div>

**Build-Time (Once):**

```
Operator Codebase
CRDs + Docs
    ↓
AI Skill
    ↓
Smart Analyzer
(context embedded)
```

**Key Benefits:**
- Context pre-baked (no runtime loading)
- Efficient, scalable analysis
- Easy to add new CRDs

</div>
<div>

**Runtime (Every Analysis):**

```
Failing Resource
    ↓
Smart Analyzer
    ├→ GitHub: Find code snippets
    └→ Check dependencies
    ↓
Rich Failures
(WHAT + WHY + HOW +
 IMPACT + CODE + GUIDANCE)
    ↓
AI Summary
    ↓
✅ Actionable Results
```

</div>
</div>

&nbsp;

---

# Real-Time Alerts 🔔

<div class="columns">
<div>

![width:100%](realtime-alert-screenshot.png)

</div>
<div>

**Automated Instant Notifications**
- Watches Result CRDs in real-time
- Notifies Teams immediately when failures detected
- Rate-limited to avoid spam
- Configurable thresholds

**Includes Code Correlation:**
- File path + line numbers
- Code snippet analysis
- Pinpoints exact code causing failures

</div>
</div>

&nbsp;

---

# Daily Health Reports ☀️

<div class="columns">
<div>

![width:100%](morning-report-screenshot.png)

</div>
<div>

**Automated 8 AM Summaries**
- Cluster health percentage (e.g., 98.8% healthy)
- Visual health bar
- Failure breakdown by namespace & type
- New vs persistent issues
- Interactive: "show all | list changes"

**Value:** Start your day knowing cluster status

</div>
</div>

&nbsp;

---

# Interactive Queries 💬

<div class="columns">
<div>

![width:80%](interactive-query-screenshot2.png)

![width:80%](interactive-query-screenshot.png)

</div>
<div>

**Ask Questions, Get AI Answers**

**Example queries:**
- "explain the connection between a CumulusGroup and CumulusPipeline"
- "how many pods running?"
- "why is X failing?"

**Bot responds:**
- ❌ Root cause
- 📝 Fix instructions
- ⚠️ Impact

</div>
</div>

&nbsp;

---

# Security 🛡️

<div class="columns">
<div>

**Read-Only Operations**

RBAC Proof:
```yaml
verbs: 
  ["get", 
   "list", 
   "watch"]
# NO write/delete
```

- Cannot modify cluster
- Reporter role only
- No destructive ops

</div>
<div>

**Work-Related Filtering**

- Rejects non-K8s questions
- "tell me a joke" → ❌
- Prompt injection protection
- Only answers cluster queries

&nbsp;

**Result:** Safe, read-only monitoring

</div>
</div>

&nbsp;

---

# Cost Efficiency 💰

**Smart Analyzer Approach:**
- Context embedded at build time (generate once)
- Small AI token usage per analysis cycle
- Scalable to 1000s of resources

**Traditional Alternatives:**
- Loading docs at runtime (every analysis)
- High AI token costs
- Not scalable

**Result:** Low API costs, efficient at scale

&nbsp;

---

# Results & Impact

<div class="columns">
<div>

**Response Quality:**
- 📝 Rich, actionable errors
  (WHAT + WHY + HOW + IMPACT)
- 🔗 Cross-operator awareness

</div>
<div>

**Cluster Visibility:**
- ⚡ < 2 second response time
- 🔍 Comprehensive health monitoring

**Team Productivity:**
- 👥 Self-service troubleshooting
- 🔍 Proactive monitoring
  (daily reports + alerts)

</div>
</div>

&nbsp;

---

# Future: Database & Analytics 🗄️

**Phase 1: Database Integration**
- Historical failure tracking
- Trend analysis over time
- Anomaly detection

**Phase 2: Expand Operator Coverage**
- Currently: AutomaticdClient, CumulusGroup
- Target: All 20+ operators
- Automated analyzer generation

&nbsp;

---

# Future: Correlation & Hardening 🔗

**Phase 3: Enhanced Correlation**
- Link failures to Git commits
- Deployment timeline integration
- Blame analysis with context

**Phase 4: Production Hardening**
- High availability
- Performance optimization
- Comprehensive monitoring
- Enable real-time alerts in production

&nbsp;

---

# Try It Yourself! 🎯

**Teams Channel:** `#automaticd#Hackathon 2026`

**Connect to:** `automaticd-e2e` cluster (ask Heimdall for access)

**Daily Reports:**
- Check channel at 8 AM for automated summaries

&nbsp;

---

<!-- _class: lead -->
<!-- _paginate: false -->

# Thank You! 🎉

**Team:** Heimdall

**Repositories:** github.tools.sap/a8d-hyperthon

**Questions?**
