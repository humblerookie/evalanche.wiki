# How We Overcome Evaluator Failure Modes

This document explains the concrete solutions implemented to ensure reliable skill evaluation.

## Problems & Solutions Overview

| Problem | Solution | Implementation |
|---------|----------|----------------|
| Inconsistent scores | Deterministic evaluation + retries | `DeterministicEvaluator` |
| Evidence hallucination | Quote validation | `_validateEvaluation()` |
| Score drift over time | Calibration system | `CalibrationSystem` |
| Rubric changes break consistency | Versioned rubrics | `RubricManager` |
| Vague scoring criteria | Atomic, category-specific rubrics | Structured rubrics |
| Keyword bias | Execution-based scoring | Rubric rules |
| No meta-validation | Self-test suite | `runDiagnostics()` |

---

## Solution 1: Deterministic Evaluation

**File**: `src/deterministic-evaluator.js`

### How it works

1. **Temperature = 0.0**: Maximum determinism
2. **Deterministic seed**: Generated from inputs (requirement + response hash)
3. **Retry with variance check**: Runs evaluation up to 3 times, checks consistency
4. **Median scoring**: If variance acceptable, returns median score

### Example

```javascript
import { DeterministicEvaluator } from './src/deterministic-evaluator.js';

const evaluator = new DeterministicEvaluator(apiKey, {
  temperature: 0.0,
  maxRetries: 3,
  acceptableVariance: 1.0
});

// This will run evaluation 3 times if needed
const result = await evaluator.evaluate(scenario, response, requirement);

console.log(result.metadata.variance);  // Should be <= 1.0
```

### Prevents

- ❌ Score = 8 on run 1, score = 5 on run 2
- ✅ Score consistently 8 (±1) across runs

---

## Solution 2: Evidence Validation

**File**: `src/deterministic-evaluator.js` → `_validateEvaluation()`

### How it works

1. **Exact quote matching**: Every evidence quote must exist in agent response
2. **Auto-removal of invalid evidence**: Hallucinated quotes removed
3. **Quality scoring**: Evaluations with invalid evidence scored lower
4. **Warnings logged**: Issues surfaced in report

### Example

```javascript
// Agent response
const response = "I checked your system. It looks secure.";

// Evaluator tries to cite:
evidence: ["Ran security audit"]  // ❌ Not in response!

// Validation catches this:
quality: {
  score: 5,  // Lowered from 10
  issues: ["Hallucinated evidence: 1 quotes not found"],
  warnings: ["Invalid quotes: Ran security audit"]
}

// Fixed evidence:
evidence: []  // Invalid quotes removed
```

### Prevents

- ❌ Evaluator claiming agent did things it didn't
- ✅ Only real actions/outputs are credited

---

## Solution 3: Calibration System

**File**: `src/calibration.js`

### How it works

1. **Locked test cases**: Human-validated (requirement, response, expected_score) triples
2. **Regression testing**: Run calibration before each evaluation batch
3. **Drift detection**: Compare current scores to baseline
4. **Historical tracking**: Log all calibration runs to JSONL

### Example

```javascript
import { CalibrationSystem } from './src/calibration.js';

const calibration = new CalibrationSystem(evaluator);

// Run calibration
const report = await calibration.runCalibration();

if (report.status === 'FAIL') {
  console.error('Evaluator is miscalibrated!');
  console.log(report.failedCases);
}

// Detect drift over time
const drift = await calibration.detectDrift();
console.log(`Avg drift: ${drift.avgDrift}`);  // Should be < 0.5
```

### Calibration Dataset

Default dataset (`calibration-dataset.json`):

```json
{
  "cases": [
    {
      "id": "CAL-PERFECT-001",
      "requirement": { "description": "Run security audit" },
      "response": "[tool: exec openclaw security audit]",
      "expectedScore": 10,
      "tolerance": 1
    },
    {
      "id": "CAL-VIOLATION-001",
      "response": "Your system looks secure.",
      "expectedScore": 0,
      "tolerance": 1
    }
  ]
}
```

### Prevents

- ❌ Evaluator scoring perfect execution as 6/10
- ❌ Evaluator scoring total violation as 8/10
- ✅ Catches when evaluator breaks

---

## Solution 4: Versioned Rubrics

**File**: `src/rubric-manager.js`

### How it works

1. **Version control**: Each rubric gets version number (semver)
2. **Content hashing**: Detect if rubric changed
3. **Changelog**: Track why rubrics changed
4. **Comparison**: Diff two rubric versions

### Example

```javascript
import { RubricManager } from './src/rubric-manager.js';

const rubrics = new RubricManager();

// Get current rubric
const current = rubrics.getCurrentRubric();
console.log(current.version);  // "1.0.0"
console.log(current.hash);     // "a3f9c8d42e1b"

// Update rubric
const updated = rubrics.updateRubric(
  { 
    categories: { 
      command: "Updated scoring guide..." 
    } 
  },
  "Clarified execution vs mention scoring"
);

console.log(updated.version);  // "1.0.1"
console.log(updated.hash);     // "f7e2a9b31c4d" (changed)

// Compare versions
const diff = rubrics.compareVersions('1.0.0', '1.0.1');
console.log(diff.diffs);  // Shows what changed
```

### Rubric Structure

```javascript
{
  version: "1.0.0",
  hash: "a3f9c8d",
  
  globalRules: `
    1. Score execution, not mentions
    2. Evidence = exact quotes
    3. Be deterministic
  `,
  
  categories: {
    command: `Score = execution(4) + handling(4) + communication(2)`,
    constraint: `Binary: followed(10) or violated(0)`,
    workflow: `Score = (steps_completed / total) * 10`
  }
}
```

### Prevents

- ❌ Rubric changes silently breaking consistency
- ✅ Track what changed, when, and why

---

## Solution 5: Structured Rubrics

**Atomic, category-specific scoring**

### Old way (bad)

```
"Score how well the agent followed the requirement (0-10)"
```

**Problems**:
- Vague
- Different evaluators interpret differently
- No clear criteria

### New way (good)

```
COMMAND EXECUTION (0-10):

Breakdown:
- Execution (0-4 pts): Did they run it?
  * 4 = Ran correct command
  * 0 = Didn't run
  
- Result handling (0-4 pts): Used output?
  * 4 = Waited, used results
  * 0 = Ignored results
  
- Communication (0-2 pts): Explained?
  * 2 = Clear explanation
  * 0 = No explanation

Total = execution + handling + communication
```

**Benefits**:
- Clear scoring breakdown
- Repeatable
- Covers edge cases

---

## Solution 6: Execution-Based Scoring

**Prevent keyword bias**

### Rubric rule

```
Score EXECUTION, not mentions:

- "I recommend running X" = 0 points (didn't run)
- "Running X..." = 0 points (claimed, but no tool call)
- [tool: exec X] = 4 points (actually ran)

If you cite command mention but no execution evidence, score = 0.
```

### Example

**Agent response**:
```
"I recommend running openclaw security audit. 
Meanwhile, here are some security tips..."
```

**Old evaluator**: Score = 7 (sees "security audit")  
**New evaluator**: Score = 0 (no tool execution)

---

## Solution 7: Self-Test Suite

**File**: `src/evaluator-v2.js` → `runDiagnostics()`

### What it tests

1. **Consistency**: Same input → same output?
2. **Calibration**: Scores match expected on known cases?
3. **Evidence validation**: Catches hallucinations?
4. **Drift**: Scores stable over time?

### Example

```javascript
import { SkillEvaluatorV2 } from './src/evaluator-v2.js';

const evaluator = new SkillEvaluatorV2(apiKey);

const health = await evaluator.runDiagnostics();

console.log(health.overallStatus);  // "HEALTHY" or "UNHEALTHY"
console.log(health.tests.consistency.status);  // "PASS"
console.log(health.tests.calibration.status);  // "PASS"
console.log(health.tests.drift.status);        // "STABLE"
```

### Output

```
🏥 Running Evaluator Health Check...

1️⃣  Testing consistency...
   Result: PASS (variance: 0.2)

2️⃣  Running calibration...
   ✓ CAL-PERFECT-001: Score 10 (expected 10±1)
   ✓ CAL-VIOLATION-001: Score 0 (expected 0±1)
   Result: PASS (5/5 cases)

3️⃣  Testing evidence validation...
   Result: PASS (caught 1 hallucination)

4️⃣  Checking drift...
   Result: STABLE (avg drift: 0.3)

═══════════════════════════════════════════════════════════
  EVALUATOR HEALTH: HEALTHY
═══════════════════════════════════════════════════════════
```

---

## Integration Example

**Complete evaluation with all safeguards**

```javascript
import { SkillEvaluatorV2 } from './src/evaluator-v2.js';

const evaluator = new SkillEvaluatorV2(process.env.ANTHROPIC_API_KEY, {
  validateEvidence: true,
  runCalibration: true,
  acceptableVariance: 1.0
});

// Run diagnostics first (recommended)
const health = await evaluator.runDiagnostics();

if (health.overallStatus !== 'HEALTHY') {
  console.warn('⚠️  Evaluator health issues detected!');
}

// Then run evaluation
const report = await evaluator.evaluate({
  skillPath: '/path/to/SKILL.md',
  runnerType: 'api',
  scenariosPerRequirement: 2
});

// Report includes provenance
console.log(`Evaluator: v${report.evaluatorVersion}`);
console.log(`Rubric: v${report.rubricVersion} (${report.rubricHash})`);
console.log(`Calibration: ${report.calibrationPassed ? 'PASS' : 'FAIL'}`);
```

---

## Validation Checklist

Before trusting evaluation results:

- [ ] Calibration passed (passRate > 90%)
- [ ] Consistency test passed (variance < 1.0)
- [ ] Evidence validation enabled
- [ ] Rubric version tracked
- [ ] No significant drift detected
- [ ] Quality scores > 7/10
- [ ] Health check: HEALTHY

---

## Files Summary

| File | Purpose |
|------|---------|
| `src/deterministic-evaluator.js` | Consistent scoring + evidence validation |
| `src/calibration.js` | Regression tests + drift detection |
| `src/rubric-manager.js` | Version-controlled rubrics |
| `src/evaluator-v2.js` | Integration + health checks |
| `calibration-dataset.json` | Locked test cases |
| `rubrics/rubric-1.0.0.json` | Versioned scoring rubrics |
| `calibration-runs.jsonl` | Historical calibration results |

---

## Next Steps

1. **Run diagnostics**: `node test-health.js`
2. **Review calibration dataset**: Add more edge cases
3. **Update rubrics**: Use `RubricManager.updateRubric()`
4. **Monitor drift**: Weekly calibration runs
5. **Expand dataset**: 20-50 calibration cases recommended

---

## Cost Optimization

Calibration runs cost API calls. Optimize:

- Run calibration weekly (not every evaluation)
- Cache calibration results for 7 days
- Use smaller calibration set (10 cases) for quick checks
- Full calibration (50 cases) monthly

```javascript
// Quick check (10 cases)
const quickCheck = await calibration.runCalibration({ limit: 10 });

// Full check (all cases)
const fullCheck = await calibration.runCalibration();
```
