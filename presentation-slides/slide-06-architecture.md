# Slide 6: Architecture

---

## How It Works

```
┌─────────────────────────────────┐
│   Kubernetes Cluster            │
│                                 │
│  ┌──────────────────────────┐  │
│  │  K8sGPT Operator         │  │
│  │  + Custom Analyzers      │  │
│  │  (we build these)        │  │
│  └──────────┬───────────────┘  │
│             │                   │
│             ▼                   │
│  ┌──────────────────────────┐  │
│  │  Teams Bridge            │  │
│  │  (we build this)         │  │
│  └──────────┬───────────────┘  │
└─────────────┼───────────────────┘
              │
              ▼
       ┌────────────┐
       │   Teams    │
       └────────────┘
```

### Deployment:
- Everything runs **IN-cluster** (simpler, more secure)
- Read-only access via Kubernetes RBAC
- Outbound-only to Teams (no ingress required for MVP)

### Key Components:
1. **K8sGPT Operator** - Scans cluster, analyzes CRDs
2. **Custom Analyzers** - Our code for our 20+ operators
3. **Teams Bridge** - Our code to format and send to Teams

---

## Speaker Notes

"Architecture is straightforward. Everything runs in-cluster - simpler deployment, better security. K8sGPT operator continuously scans the cluster using our custom analyzers for each of our 20+ operators. Results go to a Teams bridge service we build that formats messages and sends to Teams. It's read-only access controlled by Kubernetes RBAC. Outbound-only to Teams means we don't need ingress for the MVP, though we can add interactive queries later if time permits."
