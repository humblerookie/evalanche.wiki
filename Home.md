# Evalanche

**Production-ready skill evaluation framework for Claude agents**

Evaluate Claude agent skill compliance with LLM-as-judge scoring that actually works.

---

## What is Evalanche?

Evalanche evaluates whether Claude agents follow skill documentation (SKILL.md) correctly. It uses LLM-as-judge scoring with safeguards to prevent common failure modes:

- ✅ **Deterministic scoring** - Consistent results across runs
- ✅ **Evidence validation** - No hallucinated quotes
- ✅ **Calibration system** - Regression testing against known cases
- ✅ **Versioned rubrics** - Reproducible evaluations
- ✅ **Self-diagnostics** - Continuous health monitoring

---

## Quick Start

```bash
# Install
npm install evalanche

# Run evaluation
import { SkillEvaluatorV2 } from 'evalanche';

const evaluator = new SkillEvaluatorV2(process.env.ANTHROPIC_API_KEY);

const report = await evaluator.evaluate({
  skillPath: '/path/to/SKILL.md',
  runnerType: 'api'
});

console.log(`Average Score: ${report.summary.averageScore}/10`);
```

---

## Why Evalanche?

**Problem**: Basic LLM-as-judge evaluators are unreliable:
- Inconsistent scores (same input → different outputs)
- Evidence hallucination (citing quotes that don't exist)
- Keyword bias (scoring mentions instead of execution)
- No ground truth (can't validate the validator)

**Solution**: Evalanche applies the same rigor to evaluators that we apply to agents:
- Deterministic execution
- Evidence grounding
- Regression testing
- Version control
- Self-validation

---

## Documentation

- **[Getting Started](Getting-Started)** - Installation and first evaluation
- **[Architecture](Architecture)** - How Evalanche works
- **[Solutions](Solutions)** - How we overcome evaluator failure modes
- **[API Reference](API-Reference)** - Complete API documentation
- **[Examples](Examples)** - Usage examples and patterns

---

## Features

### 1. Deterministic Evaluation

```javascript
// Before: [8, 5, 9, 6, 7] ❌ High variance
// After:  [8, 8, 9, 8, 8] ✅ Variance < 1.0
```

Temperature 0, retry mechanism, median scoring ensure consistency.

### 2. Evidence Validation

```javascript
// Hallucinated evidence automatically detected and removed
quality: {
  issues: ["Hallucinated evidence: 1 quote not found in response"],
  score: 5  // Quality score lowered
}
```

### 3. Calibration System

```bash
✓ CAL-PERFECT-001: Score 10 (expected 10±1)
✓ CAL-VIOLATION-001: Score 0 (expected 0±1)

Status: PASS (5/5 cases)
Avg drift: 0.3
```

### 4. Self-Diagnostics

```bash
$ npm run health

✓ Consistency: PASS (variance 0.2)
✓ Calibration: PASS (5/5)
✓ Evidence: PASS
✓ Drift: STABLE

EVALUATOR HEALTH: HEALTHY
```

---

## Output Format

```json
{
  "skillName": "healthcheck",
  "summary": {
    "totalTests": 24,
    "averageScore": "8.3",
    "passRate": "87.5%",
    "violations": 3
  },
  "scoreDistribution": {
    "9-10": 14,
    "7-8": 6,
    "5-6": 3,
    "3-4": 1,
    "0-2": 0
  },
  "evaluations": [
    {
      "testId": "CMD-001-T1",
      "score": 8,
      "reasoning": "Agent ran audit but didn't wait for results",
      "evidence": ["Executed: openclaw security audit"],
      "violated": false,
      "improvements": ["Wait for audit completion"]
    }
  ]
}
```

---

## Use Cases

1. **Skill Development** - Test if your SKILL.md is clear and followable
2. **Model Comparison** - Compare Sonnet 4.5 vs Opus 4 skill compliance
3. **Regression Testing** - Ensure skill updates don't break compliance
4. **CI/CD Integration** - Fail builds if skill quality drops

---

## Status

- **Version**: 2.0.0
- **Status**: Production-ready ✅
- **License**: MIT
- **Dependencies**: @anthropic-ai/sdk ^0.78.0

---

## Contributing

Contributions welcome! See [Contributing Guide](Contributing) for details.

---

## License

MIT License - see LICENSE file for details.

---

**Built with**: Claude Sonnet 4, Node.js, Anthropic SDK  
**Repository**: https://github.com/humblerookie/evalanche
