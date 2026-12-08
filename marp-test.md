---
marp: true
theme: default
paginate: true
---

# DoD-Assistant Demo
## AI-Powered Kubernetes Reporter

**Hackathon 2026**

---

## The Problem

- 🏢 **20+ operators** in production
- ❌ **Generic error messages** - "field missing", "status failing"
- 🔥 **Manual troubleshooting** - DoD team overwhelmed
- 📊 **No visibility** into cluster health

---

## Our Solution

### Two-Way Teams Integration

1. **Automated Daily Reports** ☀️
   - 8 AM health summaries
   - Failure breakdowns by namespace

2. **Interactive Queries** 💬
   - Ask questions in Teams
   - Get AI-powered answers

3. **Smart Analyzers** 🧠
   - Rich, actionable error messages

---

## Architecture

```
Teams User
    ↕ (two-way)
Teams Bridge
    ↕
K8sGPT + Smart Analyzers
    ↓
SAP GenAI
    ↓
Actionable Answers
```

**Key Innovation:** Build-time intelligence instead of runtime doc loading

---

## Live Demo

**Morning Report Example:**

✅ **98.8% Healthy** (80/81 resources)
▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░

**Issues:**
- CumulusGroup: 1 failing

**Interactive:**
- "why is X failing?"
- "how many pods are running?"

---

## Results

### Token Efficiency
- **Before:** 2.75M tokens (runtime doc loading) ❌
- **After:** 110K tokens (build-time intelligence) ✅
- **Savings:** 25x reduction

### Response Quality
- ✅ Explains WHY failures happen
- ✅ Shows HOW to fix
- ✅ Identifies code location
- ✅ Shows downstream impact

---

## Key Technologies

| Component | Technology |
|-----------|------------|
| Analysis Engine | K8sGPT |
| AI Backend | SAP GenAI (OAuth) |
| Integration | Microsoft Teams |
| Smart Analyzers | AI-generated from codebases |
| Cluster | Gardener (Kubernetes) |

---

## Future Improvements

1. **Database Integration**
   - Historical failure tracking
   - Trend analysis

2. **More Operators**
   - Expand beyond AutomaticdClient
   - Cover all 20+ operators

3. **Enhanced Correlation**
   - Link failures to Git commits
   - Blame analysis

---

## Thank You! 🎉

**Questions?**

Try it yourself:
- Teams channel: #dod-assistant
- Query: "show me cluster health"

**Team:** Your Name, Colleague Names
**Repo:** github.tools.sap/a8d-hyperthon/teams-bridge
