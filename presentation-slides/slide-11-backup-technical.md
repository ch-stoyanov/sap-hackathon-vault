# Slide 11: BACKUP - Technical Details

---

## Technical Deep Dive (If Asked)

### Custom Analyzer Pattern (Go):
```go
type MyOperatorAnalyzer struct {
    Client *kubernetes.Clientset
}

func (a *MyOperatorAnalyzer) Analyze(config Config) ([]Result, error) {
    // List CRDs
    // Check status conditions
    // Return failures with context
}
```

### LLM Integration:
- K8sGPT sends: CRD status + context
- LLM returns: Root cause explanation
- Supports 15+ LLM providers + custom endpoints

### Dependency Analysis:
- Parse CRD specs for references (secretRef, configMapRef, etc.)
- Build resource graph
- When CR fails, check dependencies

---

## Speaker Notes

"Only use if audience asks for technical details. Shows analyzer code is simple - just implement an Analyze function that checks CRD status and returns failures. LLM integration: K8sGPT sends structured context, LLM explains root cause. Dependency analysis: we parse CRD specs for references, build a graph, and check dependencies when things fail."
