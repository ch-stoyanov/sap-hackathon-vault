# Core Functionality

## Priority 1: MVP Features

### 1. Daily Morning Report

**Trigger**: Scheduled CronJob (8 AM)

**Content**:
- Resource counts by status
  - `Created`
  - `FailingCreation`
  - `PendingCreation`
  - `FailingDeletion`
  - Other custom statuses
- New failures since last report
- Anomalies detected (e.g., 50+ failures overnight)
- Formatted summary sent to Teams channel

**Goal**: DoD starts day with complete overnight summary

---

### 2. Real-time Alerts

**Trigger**: Continuous monitoring

**Detection**:
- Failure spikes (abnormal number of resources failing)
- Cascading failures (multiple related CRs failing)
- Unusual patterns based on CRD status changes

**Action**: Send alert to Teams when thresholds crossed

**Goal**: Catch issues during the day without constant manual checking

**Note:** Performance degradation detection (using metrics) is out of scope for hackathon POC - can be demonstrated conceptually

---

### 3. Natural Language Queries

**Trigger**: User messages in Teams

**Example Queries**:
- "How many failed resources?"
- "Show me failing CRs in namespace X"
- "Why is namespace Y stuck?"
- "What happened overnight?"
- "Are there any issues right now?"

**Target Users**: 
- Technical: Developers, DoD
- Non-technical: PMs, QA, other stakeholders

**Goal**: Democratize cluster visibility without requiring kubectl knowledge

---

## Priority 2: Intelligence Features

### 4. Dependency Analysis

**How it Works**:
1. Parse CR specs to detect references between CRs
2. When CR A fails, check if dependent CR B exists/is healthy
3. LLM synthesizes root cause explanation

**Example Output**:
- "CR A is failing because CR B is missing"
- "CR A cannot complete because CR B is in FailingCreation state"
- "Namespace X stuck because provisioning CR Y hasn't completed"

**Goal**: Surface root causes, not just symptoms

---

## Out of Scope

❌ **Auto-remediation**: No fixing resources (dangerous, reserved for "Solver" functionality)
❌ **Write operations**: Read-only access to cluster
❌ **External API calls**: Reporter does not test connectivity or call external services (reserved for "Solver")
