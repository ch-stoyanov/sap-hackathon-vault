# Slide 5: Technical Approach

---

## Decision: Extend K8sGPT, Not Build From Scratch

### Evaluated 10+ Existing Tools:
- **Botkube**: Good Teams integration, but locked to OpenAI ❌
- **Robusta**: Good features, but alert-based (not CRD-focused) ⚠️
- **K8sGPT**: CNCF project, extensible, supports our internal LLM ✅

### Why K8sGPT:
- ✅ Apache 2.0 (open source, CNCF Sandbox)
- ✅ Supports our internal LLM proxy (required)
- ✅ Designed for custom analyzers (we add our 20+ operators)
- ✅ Production-ready operator architecture
- ✅ 70% of what we need exists - we add the rest

### What We Build:
- Custom analyzers for our operators
- Teams notification bridge
- Deployment correlation logic
- Dependency mapping

---

## Visual Suggestion
[Simple comparison table or "Why K8sGPT" with checkmarks]

---

## Speaker Notes

"We're not reinventing the wheel. I evaluated 10+ tools - Botkube has great Teams integration but requires OpenAI which we can't use. Robusta is solid but alert-based. K8sGPT is the winner: it's a CNCF Sandbox project, Apache 2.0 licensed, and critically - supports our internal LLM proxy. It's designed for exactly this: extending with custom analyzers for our specific operators. 70% of what we need already exists. We just add custom analyzers for our 20+ operators, a Teams bridge, and deployment correlation logic. We're building ON a proven foundation, not from scratch."
