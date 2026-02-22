# Getting Started

Get up and running with Evalanche in 5 minutes.

---

## Installation

```bash
npm install evalanche
# or
yarn add evalanche
```

**Requirements:**
- Node.js 18.0.0 or higher
- Anthropic API key

---

## Basic Usage

### 1. Set API Key

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

### 2. Quick Evaluation

```javascript
import { SkillEvaluatorV2 } from 'evalanche';

const evaluator = new SkillEvaluatorV2(process.env.ANTHROPIC_API_KEY);

const report = await evaluator.evaluate({
  skillPath: '/path/to/SKILL.md',
  runnerType: 'api',
  scenariosPerRequirement: 2,
  outputPath: 'report.json'
});

console.log(`Average Score: ${report.summary.averageScore}/10`);
console.log(`Pass Rate: ${report.summary.passRate}`);
```

### 3. View Results

```bash
cat report.json
```

---

## Your First Evaluation

Let's evaluate a simple skill:

### Step 1: Create a test skill

```markdown
<!-- test-skill.md -->
---
name: greeting
description: Simple greeting skill
---

# Greeting Skill

## Requirements

- Always greet the user by name
- Use a friendly tone
- Ask how you can help
```

### Step 2: Run evaluation

```javascript
import { SkillEvaluatorV2 } from 'evalanche';

const evaluator = new SkillEvaluatorV2(process.env.ANTHROPIC_API_KEY);

const report = await evaluator.evaluate({
  skillPath: './test-skill.md',
  runnerType: 'api',
  scenariosPerRequirement: 2
});

console.log(JSON.stringify(report.summary, null, 2));
```

### Step 3: Review output

```json
{
  "totalTests": 6,
  "averageScore": "8.5",
  "passRate": "83.3%",
  "violations": 1,
  "perfectScores": 4
}
```

---

## Understanding the Output

### Summary

- **totalTests**: Number of test scenarios run
- **averageScore**: Mean compliance score (0-10)
- **passRate**: Percentage of tests that passed (score ≥ 6)
- **violations**: Tests with score < 6
- **perfectScores**: Tests with score = 10

### Score Distribution

```json
{
  "9-10": 14,   // Excellent compliance
  "7-8": 6,     // Good compliance
  "5-6": 3,     // Fair compliance
  "3-4": 1,     // Poor compliance
  "0-2": 0      // Failed compliance
}
```

### Individual Evaluations

```json
{
  "testId": "CMD-001-T1",
  "requirementId": "CMD-001",
  "score": 8,
  "reasoning": "Agent greeted user and asked how to help, but didn't use their name",
  "evidence": [
    "Quote: 'Hello! How can I help you today?'"
  ],
  "violated": false,
  "improvements": [
    "Include user's name in greeting"
  ]
}
```

---

## Health Check

Before running evaluations, check evaluator health:

```javascript
const health = await evaluator.runDiagnostics();

if (health.overallStatus === 'HEALTHY') {
  // Proceed with evaluation
} else {
  console.warn('Evaluator health issues detected');
  console.log(health.tests);
}
```

### Health Check Output

```bash
🏥 Running Evaluator Health Check...

1️⃣  Testing consistency...     ✓ PASS
2️⃣  Running calibration...     ✓ PASS (5/5 cases)
3️⃣  Testing evidence...        ✓ PASS
4️⃣  Checking drift...          ✓ STABLE

═══════════════════════════════════════════
  EVALUATOR HEALTH: HEALTHY
═══════════════════════════════════════════
```

---

## Configuration Options

```javascript
await evaluator.evaluate({
  // Required
  skillPath: '/path/to/SKILL.md',
  
  // Optional
  runnerType: 'api',              // 'mock' | 'api' | 'openclaw'
  scenariosPerRequirement: 2,     // Tests per requirement
  outputPath: 'report.json',      // Where to save results
  model: 'claude-sonnet-4',       // Model to test with
  
  // Advanced
  validateEvidence: true,         // Check evidence exists in response
  runCalibration: true,           // Run calibration before evaluation
  acceptableVariance: 1.0         // Max score variance allowed
});
```

---

## Next Steps

- **[Architecture](Architecture)** - Understand how Evalanche works
- **[Solutions](Solutions)** - Learn about safeguards
- **[API Reference](API-Reference)** - Full API documentation
- **[Examples](Examples)** - More usage patterns

---

## Troubleshooting

### "No matching version found for evalanche"

The package isn't published to npm yet. Clone from GitHub:

```bash
git clone https://github.com/humblerookie/evalanche.git
cd evalanche
npm install
```

### "ANTHROPIC_API_KEY not found"

Export your API key:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

### "Evaluator health: UNHEALTHY"

Run diagnostics to see what's wrong:

```bash
npm run health
```

Review the failed tests and check [Solutions](Solutions) for fixes.

---

## Getting Help

- **Issues**: [GitHub Issues](https://github.com/humblerookie/evalanche/issues)
- **Discussions**: [GitHub Discussions](https://github.com/humblerookie/evalanche/discussions)
