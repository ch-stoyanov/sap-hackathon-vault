# Multi-User Cluster Access Plan

**Context:** Hackathon clusters need to support multiple team members working in parallel

**Approach:** SIMPLE - Shared admin access for everyone on the team

---

## Requirements

### Who Needs Access?

**Identify users:**
- [ ] Core team members working on hackathon
- [ ] Estimated users: [Fill in: e.g., 3-5 people]

---

## Recommended Setup: Shared Admin Access

**Approach:**
- Single kubeconfig with cluster-admin privileges
- Share securely with all team members
- Everyone has full access

**Why this approach:**
- ✅ Fastest setup - zero RBAC complexity
- ✅ Everyone can help debug and fix issues
- ✅ No permission roadblocks during time-limited hackathon
- ✅ Small trusted team, short duration (1 week)
- ✅ Test cluster only (not production)

**Trade-offs accepted:**
- No per-user audit trail (acceptable for hackathon)
- Trust-based (team is small and trusted)
- Everyone can break things (everyone can also fix things)

---

## Implementation Steps

### 1. Get Admin Kubeconfig

**From cluster provisioning:**
- Cluster admin kubeconfig provided when cluster is created
- Or: Extract from your kubectl config if you provisioned it
- File location: Usually `~/.kube/config` or provided by cluster admin

**Test it works:**
```bash
export KUBECONFIG=/path/to/hackathon-cluster-admin.kubeconfig
kubectl cluster-info
kubectl get nodes
```

### 2. Distribute Kubeconfig

**Share with team:**

Option 1: **Password Manager** (Recommended)
- Upload kubeconfig to shared vault (1Password, LastPass, etc.)
- Share secure link with team
- Team downloads and uses

Option 2: **Internal File Share**
- Upload to secure internal drive/SharePoint
- Restrict access to team members only
- Include setup instructions

Option 3: **Direct Share** (if secure channel exists)
- Send via encrypted email/message
- Or: In-person USB transfer if co-located

**Access Package:**
```
hackathon-cluster-access/
├── README.md                        # Setup instructions
├── hackathon-cluster-kubeconfig.yaml # THE kubeconfig (everyone uses this)
└── troubleshooting.md               # Common issues
```

**README.md (simple version):**
```markdown
# Hackathon Cluster Access

## Quick Setup

1. Download: hackathon-cluster-kubeconfig.yaml
2. Set environment variable:
   ```bash
   export KUBECONFIG=/path/to/hackathon-cluster-kubeconfig.yaml
   ```
3. Test:
   ```bash
   kubectl get nodes
   kubectl get namespaces
   ```

## Cluster Info

- Cluster: hackathon-test-cluster
- Namespace: dod-assistant (main workspace)
- Everyone has admin access - be careful!

## Useful Commands

```bash
# See what's running
kubectl get pods -n dod-assistant

# Watch logs
kubectl logs -f <pod-name> -n dod-assistant

# Get into a pod
kubectl exec -it <pod-name> -n dod-assistant -- /bin/bash
```

## Collaboration

- Everyone has full admin - coordinate before deleting things
- If you break something, tell the team in Teams channel
- Teams channel: [Link]

## Support

Issues? Ask in Teams or contact: [Your contact]
```

---

## Security Considerations (Light Touch)

### Kubeconfig Distribution

**Secure methods:**
- Password manager (1Password, LastPass)
- Internal secure file share
- Encrypted messaging (if available)

**Avoid:**
- Plain text Slack/Teams/email
- Public GitHub repos
- Unencrypted USB drives

### After Hackathon

**Clean up:**
- Delete or rotate cluster credentials
- Or: Just delete the entire cluster (if no longer needed)
- Timeline: Within 1 week of hackathon end

---

## Namespace Structure (Simple)

**Single namespace approach:**

```
dod-assistant/
  - All operators
  - All sample CRDs
  - K8sGPT operator
  - Teams bridge service
  - Everything for the hackathon
```

**Everyone works in the same namespace - simple and fast**

Optional: Create separate namespaces only if needed:
- `dod-assistant-dev` - experimental/unstable work
- `dod-assistant-demo` - final demo (keep stable)

---

## Collaboration Guidelines (Simple)

**Quick rules:**

### Do's
- ✅ Announce in Teams before deleting important stuff
- ✅ Label your test resources: `owner: <yourname>`
- ✅ If you break something, tell everyone immediately
- ✅ Help each other debug

### Don'ts
- ❌ Don't commit kubeconfig to Git
- ❌ Don't delete operators without asking
- ❌ Don't deploy to `dod-assistant-demo` without coordination (if it exists)

**That's it. Keep it simple, communicate, move fast.**

---

## Monitoring (Optional)

**If you want to see activity:**

```bash
# Recent events
kubectl get events -n dod-assistant --sort-by='.lastTimestamp'

# What's running
kubectl get all -n dod-assistant

# Resource usage
kubectl top pods -n dod-assistant
```

**Or use k9s** (nice terminal UI):
```bash
brew install k9s
k9s -n dod-assistant
```

---

## Pre-Hackathon Testing

**Quick test before Day 1:**
- [ ] Share kubeconfig with one teammate
- [ ] Have them run: `kubectl get nodes`
- [ ] Verify they can deploy a test pod
- [ ] Done!

---

## Checklist

- [ ] Get admin kubeconfig from cluster setup
- [ ] Test it works (kubectl get nodes)
- [ ] Create simple README with setup instructions
- [ ] Share kubeconfig securely (password manager or secure drive)
- [ ] Have at least one teammate test access
- [ ] Share Teams channel link for coordination
- [ ] Done! (5 steps total)

---

## References

- Kubernetes RBAC: https://kubernetes.io/docs/reference/access-authn-authz/rbac/
- kubeconfig: https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/
- [[Pre-Hackathon-Checklist|Pre-Hackathon Tasks]]
- [[Technical-Constraints|Technical Environment]]
