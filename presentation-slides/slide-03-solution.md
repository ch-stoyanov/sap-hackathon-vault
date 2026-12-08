# Slide 3: What We're Building

---

## AI-Powered Reporter: Read-Only, Safe, Intelligent

### Core Idea:
AI assistant that monitors cluster health and reports issues proactively

### Key Capabilities:
1. **Daily Reports** - Morning summary of overnight issues
2. **Real-Time Alerts** - Instant notification when failures spike
3. **Natural Language Queries** - "Why is namespace X failing?" → Get AI explanation
4. **Dependency Analysis** - Understand why CR A failed (because CR B is missing)
5. **Change Correlation** - Link failures to recent deployments automatically
6. **Smart Filtering** - Learn which failures auto-resolve vs. need attention

### Interaction:
- Teams channel for reports/alerts/queries
- kubectl exec for power users

---


---

## Speaker Notes

"We're building a Reporter bot - read-only, completely safe. It watches our cluster, understands what's happening, and reports intelligently. Daily morning reports so DoD starts the day informed. Real-time alerts when things go wrong. Natural language queries so anyone can ask 'why is X failing' and get an AI-powered explanation that considers dependencies and recent changes. It automatically links failures to deployments - so when that 10-minute pipeline completes and things break, we know immediately which commit caused it."
