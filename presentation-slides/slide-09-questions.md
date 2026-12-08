# Slide 9: Common Questions

---

## Addressing Concerns

### Q: Why not just use K8sGPT out of the box?
**A:** K8sGPT doesn't understand our custom operators. We need analyzers for our 20+ specific CRDs. Also need Teams integration and deployment correlation.

### Q: What about Botkube or other tools?
**A:** Botkube requires OpenAI (we need internal LLM). Robusta is alert-based (not CRD-focused). K8sGPT is the best fit.

### Q: Is this secure?
**A:** Yes - read-only RBAC, runs in-cluster, uses internal LLM proxy (no external API calls), standard K8s security model.

### Q: What if it fails?
**A:** It's a helper tool, not critical path. If bot is down, DoD continues normal operations. No dependencies.

### Q: Will this work at our scale (20k resources)?
**A:** K8sGPT has filter system to scope analysis. We'll validate during pre-hackathon research. Fallback: optimize analyzers to be selective.

---

## Speaker Notes

"Let me address common concerns. 'Why not just use K8sGPT?' - Because it doesn't know our custom operators. We need to teach it about our 20+ CRDs. 'What about Botkube?' - Requires OpenAI, we need our internal LLM. 'Is it secure?' - Yes, standard K8s security: read-only RBAC, runs in-cluster, uses our internal LLM, no external calls. 'What if it fails?' - It's a helper tool. If the bot is down, DoD keeps working normally. No critical dependencies. 'Will it scale?' - K8sGPT has filtering to scope analysis. We'll validate in pre-hackathon research, and we have fallback plans to optimize if needed."
