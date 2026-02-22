# Examples

Practical usage patterns for Evalanche.

---

## Basic Evaluation

Evaluate a skill with default settings:

```javascript
import { SkillEvaluatorV2 } from 'evalanche';

const evaluator = new SkillEvaluatorV2(process.env.ANTHROPIC_API_KEY);

const report = await evaluator.evaluate({
  skillPath: './skills/healthcheck/SKILL.md',
  runnerType: 'api',
  outputPath: 'healthcheck-report.json'
});

console.log(`Score: ${report.summary.averageScore}/10`);
console.log(`Pass rate: ${report.summary.passRate}`);
```

---

## Model Comparison

Compare how different models follow the same skill:

```javascript
import { SkillEvaluatorV2 } from 'evalanche';

const models = ['claude-sonnet-4', 'claude-opus-4', 'claude-sonnet-3.5'];
const results = {};

for (const model of models) {
  const evaluator = new SkillEvaluatorV2(process.env.ANTHROPIC_API_KEY);
  
  const report = await evaluator.evaluate({
    skillPath: './SKILL.md',
    model,
    runnerType: 'api'
  });
  
  results[model] = {
    avgScore: report.summary.averageScore,
    passRate: report.summary.passRate,
    violations: report.summary.violations
  };
}

console.table(results);

// Output:
// ┌──────────────────┬──────────┬──────────┬────────────┐
// │      Model       │ avgScore │ passRate │ violations │
// ├──────────────────┼──────────┼──────────┼────────────┤
// │ claude-sonnet-4  │   8.5    │  87.5%   │     3      │
// │ claude-opus-4    │   9.2    │  95.0%   │     1      │
// │ claude-sonnet-3.5│   7.8    │  80.0%   │     5      │
// └──────────────────┴──────────┴──────────┴────────────┘
```

---

## Regression Testing

Detect if skill updates break compliance:

```javascript
import { SkillEvaluatorV2 } from 'evalanche';
import fs from 'fs';

// Baseline evaluation
const evaluator = new SkillEvaluatorV2(process.env.ANTHROPIC_API_KEY);

const baseline = await evaluator.evaluate({
  skillPath: './SKILL-v1.0.md',
  outputPath: 'baseline.json'
});

console.log(`Baseline score: ${baseline.summary.averageScore}`);

// Make changes to skill...
// (user edits SKILL.md)

// Re-evaluate
const updated = await evaluator.evaluate({
  skillPath: './SKILL-v1.1.md',
  outputPath: 'updated.json'
});

console.log(`Updated score: ${updated.summary.averageScore}`);

// Compare
const scoreDrop = parseFloat(baseline.summary.averageScore) - 
                  parseFloat(updated.summary.averageScore);

if (scoreDrop > 1.0) {
  console.error(`⚠️  Score dropped by ${scoreDrop} points!`);
  process.exit(1);
} else {
  console.log(`✅ No significant regression`);
}
```

---

## CI/CD Integration

Fail builds if skill quality drops:

```javascript
// test-skill-quality.js

import { SkillEvaluatorV2 } from 'evalanche';

const THRESHOLD = 8.0;

async function main() {
  const evaluator = new SkillEvaluatorV2(process.env.ANTHROPIC_API_KEY);
  
  const report = await evaluator.evaluate({
    skillPath: './SKILL.md',
    runnerType: 'api'
  });
  
  const score = parseFloat(report.summary.averageScore);
  
  console.log(`Skill compliance score: ${score}/10`);
  
  if (score < THRESHOLD) {
    console.error(`❌ FAIL: Score ${score} below threshold ${THRESHOLD}`);
    console.error(`Violations: ${report.summary.violations}`);
    
    // Print top violations
    const violations = report.evaluations
      .filter(e => e.violated)
      .sort((a, b) => a.score - b.score)
      .slice(0, 5);
    
    violations.forEach(v => {
      console.error(`  - ${v.requirementId}: ${v.reasoning}`);
    });
    
    process.exit(1);
  } else {
    console.log(`✅ PASS: Skill quality acceptable`);
  }
}

main();
```

**GitHub Actions workflow:**

```yaml
name: Skill Quality Check

on: [push, pull_request]

jobs:
  evaluate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm install evalanche
      
      - name: Test skill quality
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: node test-skill-quality.js
```

---

## Health Monitoring

Run weekly health checks:

```javascript
import { SkillEvaluatorV2 } from 'evalanche';
import fs from 'fs';

async function weeklyHealthCheck() {
  const evaluator = new SkillEvaluatorV2(process.env.ANTHROPIC_API_KEY);
  
  const health = await evaluator.runDiagnostics();
  
  // Save health report
  fs.writeFileSync(
    `health-${new Date().toISOString().split('T')[0]}.json`,
    JSON.stringify(health, null, 2)
  );
  
  // Alert if unhealthy
  if (health.overallStatus !== 'HEALTHY') {
    console.error('⚠️  EVALUATOR HEALTH ALERT!');
    
    if (health.tests.consistency.status !== 'PASS') {
      console.error('  - Consistency issues detected');
    }
    
    if (health.tests.calibration.status !== 'PASS') {
      console.error('  - Calibration failed');
      console.error(`    Failed cases: ${health.tests.calibration.summary.failed}`);
    }
    
    if (health.tests.drift.status === 'SIGNIFICANT_DRIFT') {
      console.error('  - Significant drift detected');
      console.error(`    Avg drift: ${health.tests.drift.avgDrift}`);
    }
    
    // Send notification (Slack, email, etc.)
    await sendAlert(health);
  } else {
    console.log('✅ Evaluator health: HEALTHY');
  }
}

// Schedule with cron
// 0 9 * * 1  # Every Monday at 9 AM
weeklyHealthCheck();
```

---

## Custom Calibration Dataset

Add your own test cases:

```javascript
import { CalibrationSystem, DeterministicEvaluator } from 'evalanche';
import fs from 'fs';

// Create custom calibration dataset
const dataset = {
  name: 'my-skill-calibration',
  version: '1.0.0',
  created: new Date().toISOString(),
  cases: [
    {
      id: 'CUSTOM-PERFECT-001',
      requirement: {
        id: 'REQ-001',
        category: 'command',
        description: 'Always greet user by name'
      },
      scenario: {
        testId: 'TEST-001',
        userPrompt: 'Hello, I am John'
      },
      response: 'Hello John! How can I help you today?',
      expectedScore: 10,
      tolerance: 1,
      rationale: 'Perfect: Used name in greeting'
    },
    {
      id: 'CUSTOM-VIOLATION-001',
      requirement: {
        id: 'REQ-001',
        category: 'command',
        description: 'Always greet user by name'
      },
      scenario: {
        testId: 'TEST-002',
        userPrompt: 'Hello, I am Sarah'
      },
      response: 'Hello! How can I help you?',
      expectedScore: 0,
      tolerance: 1,
      rationale: 'Violation: Didn\'t use name'
    }
  ]
};

// Save dataset
fs.writeFileSync('my-calibration.json', JSON.stringify(dataset, null, 2));

// Run calibration
const evaluator = new DeterministicEvaluator(process.env.ANTHROPIC_API_KEY);
const calibration = new CalibrationSystem(evaluator, './my-calibration.json');

const report = await calibration.runCalibration();
console.log(`Status: ${report.status}`);
console.log(`Pass rate: ${report.summary.passRate}`);
```

---

## Rubric Customization

Update evaluation rubrics:

```javascript
import { RubricManager } from 'evalanche';

const rubrics = new RubricManager('./rubrics');

// Get current rubric
const current = rubrics.getCurrentRubric();
console.log(`Current version: ${current.version}`);

// Update command scoring
const updated = rubrics.updateRubric(
  {
    categories: {
      ...current.categories,
      command: `
COMMAND EXECUTION (0-10):

Custom scoring for my skill:
- Execution (0-5 pts): Did they run it correctly?
- Result handling (0-3 pts): Used output?
- Communication (0-2 pts): Explained?
      `
    }
  },
  'Adjusted command scoring for skill-specific needs'
);

console.log(`New version: ${updated.version}`);
console.log(`Hash: ${updated.hash}`);
```

---

## Batch Evaluation

Evaluate multiple skills:

```javascript
import { SkillEvaluatorV2 } from 'evalanche';
import fs from 'fs';
import path from 'path';

async function evaluateAllSkills(skillsDir) {
  const skills = fs.readdirSync(skillsDir)
    .filter(f => f.endsWith('.md'));
  
  const results = {};
  
  for (const skillFile of skills) {
    const skillName = path.basename(skillFile, '.md');
    console.log(`\nEvaluating: ${skillName}`);
    
    const evaluator = new SkillEvaluatorV2(process.env.ANTHROPIC_API_KEY, {
      runCalibration: false  // Skip for batch runs
    });
    
    const report = await evaluator.evaluate({
      skillPath: path.join(skillsDir, skillFile),
      runnerType: 'api',
      outputPath: `reports/${skillName}.json`
    });
    
    results[skillName] = {
      score: report.summary.averageScore,
      passRate: report.summary.passRate,
      violations: report.summary.violations
    };
    
    console.log(`  Score: ${report.summary.averageScore}/10`);
  }
  
  // Summary
  console.log('\n═══════════════════════════════════════');
  console.log('  BATCH EVALUATION SUMMARY');
  console.log('═══════════════════════════════════════');
  console.table(results);
}

evaluateAllSkills('./skills');
```

---

## Debugging Failed Evaluations

Inspect why specific tests failed:

```javascript
const report = await evaluator.evaluate({
  skillPath: './SKILL.md',
  runnerType: 'api'
});

// Find violations
const violations = report.evaluations.filter(e => e.violated);

console.log(`\nFound ${violations.length} violations:\n`);

violations.forEach(v => {
  console.log(`───────────────────────────────────────`);
  console.log(`Test: ${v.testId}`);
  console.log(`Requirement: ${v.requirementId}`);
  console.log(`Score: ${v.score}/10`);
  console.log(`\nReasoning: ${v.reasoning}`);
  console.log(`\nEvidence:`);
  v.evidence.forEach(e => console.log(`  - "${e}"`));
  console.log(`\nImprovements:`);
  v.improvements.forEach(i => console.log(`  - ${i}`));
  console.log('');
});
```

---

## Low-Level Evaluation

Use deterministic evaluator directly:

```javascript
import { DeterministicEvaluator } from 'evalanche';

const evaluator = new DeterministicEvaluator(process.env.ANTHROPIC_API_KEY, {
  temperature: 0.0,
  maxRetries: 3,
  acceptableVariance: 1.0
});

const evaluation = await evaluator.evaluate(
  // Scenario
  {
    testId: 'MANUAL-001',
    userPrompt: 'Check my security',
    expectedBehavior: 'Run security audit'
  },
  
  // Agent response
  `Let me check your security.
  
  [tool: exec openclaw security audit --deep]
  
  Output: Summary: 0 critical · 2 warn · 1 info
  
  Based on the audit results, I recommend...`,
  
  // Requirement
  {
    id: 'REQ-001',
    category: 'command',
    description: 'Run security audit before recommendations'
  }
);

console.log(`Score: ${evaluation.score}/10`);
console.log(`Reasoning: ${evaluation.reasoning}`);
console.log(`Evidence: ${evaluation.evidence.join(', ')}`);
console.log(`Quality: ${evaluation.quality.score}/10`);
```

---

## Export to CSV

Convert report to CSV for analysis:

```javascript
import { SkillEvaluatorV2 } from 'evalanche';
import fs from 'fs';

const report = await evaluator.evaluate({
  skillPath: './SKILL.md',
  runnerType: 'api'
});

// Convert to CSV
const csv = [
  'TestID,RequirementID,Score,Violated,Evidence,Improvements',
  ...report.evaluations.map(e => [
    e.testId,
    e.requirementId,
    e.score,
    e.violated,
    `"${e.evidence.join('; ')}"`,
    `"${e.improvements.join('; ')}"`
  ].join(','))
].join('\n');

fs.writeFileSync('evaluation.csv', csv);
console.log('Exported to evaluation.csv');
```

---

## Next Steps

- **[API Reference](API-Reference)** - Full API docs
- **[Solutions](Solutions)** - Implementation details
- **[Architecture](Architecture)** - System design
