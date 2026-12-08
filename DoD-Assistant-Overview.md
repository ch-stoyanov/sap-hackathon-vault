# DoD-Assistant Bot: Reporter Mode

## Project Overview

AI-powered assistant for Dev on Duty (DoD) role to monitor and report on cloud-native platform cluster health.

**Timeline**: 5 work days (1 week) for hackathon POC on test cluster
**Scheduled**: ~1 month from now
**Scope**: Reporter functionality only (read-only, safe operations)

---

## Core Problem

Dev on Duty monitors 20+ operators managing thousands of CRDs with complex dependencies. Too much to watch manually - need AI-powered assistance for proactive monitoring and accessible reporting.

### Current DoD Responsibilities
- Handle bugs (resources with abnormal status)
- Monitor scaling issues (overnight resource spikes)
- Catch deployment degradations (broken PRs auto-deployed)
- Respond to various operator failures

### Pain Points
- Too many resources to monitor manually
- Complex CR interdependencies hard to trace
- Bad deployments missed during 10+ min pipeline delays
- Non-technical stakeholders need dev help for simple queries

---

## Links

- [[Technical-Constraints|Technical Constraints & Environment]]
- [[Core-Functionality|Core Functionality]]
- [[Extensions|Extensions & Nice-to-Haves]]
- [[Architecture|Architecture Design]]
- [[User-Interaction-Design|User Interaction Design]]
- [[Next-Steps|Next Steps & Open Questions]]
- [[Observability-Strategy|Observability Integration Approach]]
