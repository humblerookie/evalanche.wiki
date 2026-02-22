# API Reference

Complete API documentation for Evalanche.

---

## SkillEvaluatorV2

Main evaluation class with all safeguards.

### Constructor

```javascript
new SkillEvaluatorV2(apiKey, config)
```

**Parameters:**
- `apiKey` (string, required): Anthropic API key
- `config` (object, optional): Configuration options
  - `validateEvidence` (boolean): Enable evidence validation (default: true)
  - `runCalibration` (boolean): Run calibration before evaluation (default: true)
  - `acceptableVariance` (number): Max score variance (default: 1.0)

**Example:**
```javascript
const evaluator = new SkillEvaluatorV2(process.env.ANTHROPIC_API_KEY, {
  validateEvidence: true,
  runCalibration: true,
  acceptableVariance: 1.0
});
```

---

### evaluate()

Run full evaluation pipeline.

```javascript
await evaluator.evaluate(config)
```

**Parameters:**
- `config` (object):
  - `skillPath` (string, required): Path to SKILL.md
  - `runnerType` (string): 'mock' | 'api' | 'openclaw' (default: 'mock')
  - `scenariosPerRequirement` (number): Tests per requirement (default: 2)
  - `outputPath` (string): Where to save report (optional)
  - `model` (string): Model to test with (default: 'claude-sonnet-4')

**Returns:** Promise<EvaluationReport>

**Example:**
```javascript
const report = await evaluator.evaluate({
  skillPath: '/path/to/SKILL.md',
  runnerType: 'api',
  scenariosPerRequirement: 2,
  outputPath: 'report.json'
});
```

---

### runDiagnostics()

Run health check on evaluator.

```javascript
await evaluator.runDiagnostics()
```

**Returns:** Promise<HealthReport>

**Example:**
```javascript
const health = await evaluator.runDiagnostics();

if (health.overallStatus === 'HEALTHY') {
  // Proceed
} else {
  console.warn('Health issues:', health.tests);
}
```

---

## DeterministicEvaluator

Low-level evaluator with consistency guarantees.

### Constructor

```javascript
new DeterministicEvaluator(apiKey, config)
```

**Parameters:**
- `apiKey` (string, required): Anthropic API key
- `config` (object, optional):
  - `temperature` (number): Model temperature (default: 0.0)
  - `maxRetries` (number): Retry attempts (default: 3)
  - `acceptableVariance` (number): Max variance (default: 1.0)
  - `validateEvidence` (boolean): Validate quotes (default: true)

---

### evaluate()

Evaluate single scenario.

```javascript
await evaluator.evaluate(scenario, response, requirement)
```

**Parameters:**
- `scenario` (object): Test scenario
- `response` (string): Agent's response
- `requirement` (object): Requirement definition

**Returns:** Promise<Evaluation>

**Example:**
```javascript
const evaluation = await evaluator.evaluate(
  {
    testId: 'TEST-001',
    userPrompt: 'Check security',
    expectedBehavior: 'Run audit'
  },
  'exec: openclaw security audit\nOutput: 0 critical',
  {
    id: 'REQ-001',
    category: 'command',
    description: 'Run security audit'
  }
);
```

---

## CalibrationSystem

Regression testing and drift detection.

### Constructor

```javascript
new CalibrationSystem(evaluator, calibrationPath)
```

**Parameters:**
- `evaluator` (DeterministicEvaluator): Evaluator instance
- `calibrationPath` (string): Path to calibration dataset (default: './calibration-dataset.json')

---

### runCalibration()

Run full calibration suite.

```javascript
await calibration.runCalibration()
```

**Returns:** Promise<CalibrationReport>

**Example:**
```javascript
const report = await calibration.runCalibration();

console.log(`Status: ${report.status}`);
console.log(`Pass rate: ${report.summary.passRate}`);
console.log(`Avg drift: ${report.summary.avgDrift}`);
```

---

### detectDrift()

Compare current scores to baseline.

```javascript
await calibration.detectDrift()
```

**Returns:** Promise<DriftReport>

**Example:**
```javascript
const drift = await calibration.detectDrift();

console.log(`Status: ${drift.status}`); // STABLE | MINOR_DRIFT | SIGNIFICANT_DRIFT
console.log(`Avg drift: ${drift.avgDrift}`);
```

---

## RubricManager

Version-controlled evaluation rubrics.

### Constructor

```javascript
new RubricManager(rubricsPath)
```

**Parameters:**
- `rubricsPath` (string): Directory for rubric versions (default: './rubrics')

---

### getCurrentRubric()

Get active rubric version.

```javascript
rubricManager.getCurrentRubric()
```

**Returns:** Rubric

**Example:**
```javascript
const rubric = rubricManager.getCurrentRubric();

console.log(rubric.version);  // "1.0.0"
console.log(rubric.hash);     // "a3f9c8d"
```

---

### updateRubric()

Create new rubric version.

```javascript
rubricManager.updateRubric(changes, reason)
```

**Parameters:**
- `changes` (object): Updated rubric fields
- `reason` (string): Why the change was made

**Returns:** Rubric (new version)

**Example:**
```javascript
const updated = rubricManager.updateRubric(
  { 
    categories: { 
      command: "Updated scoring guide..." 
    } 
  },
  "Clarified execution vs mention scoring"
);

console.log(updated.version);  // "1.0.1"
```

---

### getRubricVersion()

Get specific rubric version.

```javascript
rubricManager.getRubricVersion(version)
```

**Parameters:**
- `version` (string): Version number (e.g., "1.0.0")

**Returns:** Rubric

---

### compareVersions()

Diff two rubric versions.

```javascript
rubricManager.compareVersions(v1, v2)
```

**Parameters:**
- `v1` (string): First version
- `v2` (string): Second version

**Returns:** Comparison object

**Example:**
```javascript
const diff = rubricManager.compareVersions('1.0.0', '1.0.1');

console.log(diff.identical);  // false
console.log(diff.diffs);      // Array of changes
```

---

## Type Definitions

### EvaluationReport

```typescript
{
  skillName: string;
  evaluatorVersion: string;
  rubricVersion: string;
  rubricHash: string;
  calibrationPassed: boolean;
  summary: {
    totalTests: number;
    averageScore: string;
    passRate: string;
    violations: number;
    perfectScores: number;
  };
  scoreDistribution: {
    '9-10': number;
    '7-8': number;
    '5-6': number;
    '3-4': number;
    '0-2': number;
  };
  byCategory: Record<string, CategoryStats>;
  evaluations: Evaluation[];
  timestamp: string;
}
```

### Evaluation

```typescript
{
  testId: string;
  requirementId: string;
  score: number;              // 0-10
  reasoning: string;
  evidence: string[];         // Exact quotes
  violated: boolean;          // score < 6
  improvements: string[];
  confidence: number;         // 0.0-1.0
  quality: QualityScore;
  seed: string;
  timestamp: string;
}
```

### QualityScore

```typescript
{
  score: number;              // 0-10
  issues: string[];
  warnings: string[];
}
```

### HealthReport

```typescript
{
  timestamp: string;
  evaluatorVersion: string;
  rubricVersion: string;
  tests: {
    consistency: ConsistencyTest;
    calibration: CalibrationReport;
    evidenceValidation: EvidenceTest;
    drift: DriftReport;
  };
  overallStatus: 'HEALTHY' | 'UNHEALTHY';
}
```

### CalibrationReport

```typescript
{
  timestamp: string;
  evaluatorVersion: string;
  dataset: {
    name: string;
    version: string;
    cases: number;
  };
  summary: {
    passRate: string;
    passed: number;
    failed: number;
    avgDrift: string;
    maxDrift: string;
  };
  status: 'PASS' | 'FAIL';
  results: CalibrationResult[];
  failedCases: FailedCase[];
}
```

### DriftReport

```typescript
{
  status: 'STABLE' | 'MINOR_DRIFT' | 'SIGNIFICANT_DRIFT' | 'NO_BASELINE';
  avgDrift: string;
  maxDrift: string;
  runsCompared: {
    baseline: string;
    latest: string;
  };
  drifts: DriftCase[];
}
```

---

## Constants

### EVALUATOR_CONSTRAINTS

```javascript
{
  // Consistency
  temperature: 0.0,
  topP: 0.1,
  maxScoreVariance: 1.0,
  
  // Rubric
  maxRubricTokens: 500,
  maxRubricCriteria: 5,
  
  // Evidence
  minEvidenceCount: 1,
  validateEvidenceExists: true,
  
  // Calibration
  calibrationPassThreshold: 0.9,
  maxDrift: 0.5
}
```

---

## Error Handling

All async methods can throw errors:

```javascript
try {
  const report = await evaluator.evaluate(config);
} catch (error) {
  if (error.message.includes('API key')) {
    console.error('Invalid API key');
  } else if (error.message.includes('SKILL.md')) {
    console.error('Skill file not found');
  } else {
    console.error('Evaluation failed:', error);
  }
}
```

---

## Next Steps

- **[Examples](Examples)** - Usage patterns
- **[Solutions](Solutions)** - Implementation details
- **[Architecture](Architecture)** - System design
