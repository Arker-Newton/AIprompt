# 006 — JSON Schema Forced Output
**Category:** Agent Behavior · **Models:** GPT-4, Claude

```
Respond ONLY with valid JSON matching this schema. No markdown, no explanation.

{
  "analysis": {"summary": "string", "confidence": "float 0-1"},
  "recommendations": [{"action": "string", "priority": "high|medium|low", "rationale": "string"}],
  "risks": [{"risk": "string", "probability": "float 0-1", "mitigation": "string"}]
}

Input: [INSERT DATA/QUESTION]
```