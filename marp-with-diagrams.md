---
marp: true
theme: default
paginate: true
---

# DoD-Assistant Architecture

```mermaid
graph TB
    A[👤 Teams User] <-->|Two-Way| B[Teams Bridge]
    B <-->|Watch Results| C[K8sGPT Operator]
    C -->|Analyze| D[Kubernetes Resources]
    C <-->|AI Analysis| E[SAP GenAI]
    
    F[Smart Analyzer Skill] -.->|Generate Once| C
    G[Operator Codebase] -.->|Input| F
    
    style A fill:#4ecdc4
    style B fill:#ff6b6b
    style C fill:#ffe66d
    style E fill:#a8e6cf
    style F fill:#dcd6f7
```

---

# System Flow

```mermaid
sequenceDiagram
    participant User
    participant Teams
    participant Bridge
    participant K8sGPT
    participant GenAI
    
    User->>Teams: "why is X failing?"
    Teams->>Bridge: POST query
    Bridge->>K8sGPT: Fetch Result CRD
    K8sGPT-->>Bridge: Rich failure details
    Bridge->>GenAI: Analyze + format
    GenAI-->>Bridge: Actionable answer
    Bridge->>Teams: Send response
    Teams-->>User: Display answer
```

---

# Smart Analyzer Generation

```mermaid
flowchart LR
    A[Operator Code] --> B[AI Skill]
    C[CRD Specs] --> B
    D[Documentation] --> B
    
    B --> E[Smart Analyzer]
    
    E --> F[Validation Rules]
    E --> G[Relationship Checks]
    E --> H[Fix Suggestions]
    
    F --> I[K8sGPT]
    G --> I
    H --> I
    
    I --> J[Rich Results]
    
    style B fill:#ffd93d
    style E fill:#6bcf7f
    style J fill:#4d96ff
```

---

# Token Efficiency Comparison

```mermaid
pie title Token Usage
    "Smart Analyzer (110K)" : 4
    "Runtime Doc Loading (2.75M)" : 96
```

**Result:** 25x more efficient!

---

# Before vs After

```mermaid
graph LR
    subgraph "Before (Generic Errors)"
        A1[Error Detected] --> A2[Generic Message]
        A2 --> A3[Manual Investigation]
        A3 --> A4[Read Docs]
        A4 --> A5[Fix Applied]
    end
    
    subgraph "After (Smart Analyzers)"
        B1[Error Detected] --> B2[Rich Analysis]
        B2 --> B5[Fix Applied]
    end
    
    style A3 fill:#ff6b6b
    style A4 fill:#ff6b6b
    style B2 fill:#4ecdc4
```

---

# Daily Report Structure

```mermaid
graph TD
    A[CronJob 8 AM] --> B[Query Result CRDs]
    B --> C[Aggregate by Namespace]
    C --> D[Calculate Health %]
    C --> E[Group by Resource Type]
    C --> F[Identify New/Persistent]
    
    D --> G[Format Report]
    E --> G
    F --> G
    
    G --> H[Send to Teams]
    
    style A fill:#ffe66d
    style G fill:#a8e6cf
    style H fill:#4ecdc4
```

---

# Component Interaction

```mermaid
graph TB
    subgraph "Cluster"
        K8s[Kubernetes]
        Results[Result CRDs]
    end
    
    subgraph "Analysis Layer"
        K8sGPT[K8sGPT Operator]
        Analyzers[Smart Analyzers]
    end
    
    subgraph "Integration Layer"
        Bridge[Teams Bridge]
        Cron[CronJob]
    end
    
    subgraph "External Services"
        GenAI[SAP GenAI]
        Teams[Microsoft Teams]
    end
    
    K8s --> K8sGPT
    Analyzers --> K8sGPT
    K8sGPT --> Results
    Results --> Bridge
    Results --> Cron
    Bridge <--> GenAI
    Cron <--> GenAI
    Bridge --> Teams
    Cron --> Teams
    
    style K8sGPT fill:#ffe66d
    style Bridge fill:#ff6b6b
    style GenAI fill:#a8e6cf
```

---

# Results Metrics

```mermaid
graph LR
    A[98.8% Healthy] --> B{Cluster Status}
    C[80/81 Resources] --> B
    D[1 Failure] --> B
    
    B --> E[CumulusGroup: 1]
    
    style A fill:#4ecdc4
    style D fill:#ff6b6b
```

**Actionable:** Query specific failures for details

---

# Thank You! 🎉

```mermaid
mindmap
  root((DoD Assistant))
    Two-Way Teams
      Automated Reports
      Interactive Queries
    Smart Analyzers
      Build-Time Intelligence
      Token Efficient
    SAP GenAI
      OAuth Integration
      Actionable Answers
    Future
      Database
      More Operators
      Enhanced Correlation
```

**Questions?**
