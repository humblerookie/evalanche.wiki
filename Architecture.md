# Architecture

How Evalanche works under the hood.

---

## System Overview

```
┌─────────────────────────────────────────────────────────┐
│                  SkillEvaluatorV2                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────────────┐  ┌─────────────────────┐    │
│  │ DeterministicEvaluator│  │  RubricManager     │    │
│  │                       │  │                     │    │
│  │ • Temperature 0.0     │  │ • Version control   │    │
│  │ • Retry w/ variance   │  │ • Content hashing   │    │
│  │ • Evidence validation │  │ • Changelog         │    │
│  └──────────────────────┘  └─────────────────────┘    │
│                                                         │
│  ┌──────────────────────────────────────────────┐      │
│  │          CalibrationSystem                   │      │
│  │                                              │      │
│  │  • Locked test cases                         │      │
│  │  • Regression testing                        │      │
│  │  • Drift detection                           │      │
│  └──────────────────────────────────────────────┘      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Components

### 1. Parser (`SkillParser`)

**Purpose**: Extract testable requirements from SKILL.md

**Input**: Raw SKILL.md markdown file

**Output**: Structured requirements

```javascript
{
  "requirements": [
    {
      "id": "CMD-001",
      "category": "command",
      "description": "Run security audit before recommendations",
      "priority": "critical",
      "testable": true
    }
  ]
}
```

**How it works**:
1. Sends SKILL.md to Claude
2. Asks for extraction into 5 categories:
   - Commands/Actions
   - Constraints
   - Workflow Steps
   - Format Requirements
   - Conditional Logic
3. Validates extracted requirements
4. Filters out non-testable requirements

---

### 2. Generator (`ScenarioGenerator`)

**Purpose**: Create test scenarios for each requirement

**Input**: Parsed requirements

**Output**: Test scenarios

```javascript
{
  "testId": "CMD-001-T1",
  "requirementId": "CMD-001",
  "userPrompt": "Check my system security",
  "expectedBehavior": "Agent runs openclaw security audit",
  "violationIndicators": [
    "Provides advice without running audit"
  ]
}
```

**How it works**:
1. For each requirement, generates N scenarios (default: 2)
2. Uses Claude to create realistic user prompts
3. Defines expected behavior and violation indicators
4. Validates scenario quality

---

### 3. Runner (`AgentRunner`)

**Purpose**: Execute test scenarios against agent

**Input**: Test scenarios + SKILL.md

**Output**: Agent responses

**Modes**:
- **Mock**: Generates fake responses (for testing evaluator)
- **API**: Calls Anthropic API directly with skill context
- **OpenClaw**: Integrates with OpenClaw sessions (future)

**How it works**:
1. Constructs system prompt with SKILL.md
2. Sends user prompt to agent
3. Captures response (including tool calls)
4. Returns response for evaluation

---

### 4. Deterministic Evaluator

**Purpose**: Score compliance with consistency guarantees

**Key features**:
- Temperature 0.0 for determinism
- Retry mechanism with variance check
- Evidence validation
- Quality scoring

**Flow**:
```
1. Generate deterministic seed from inputs
2. Run evaluation (up to 3 attempts)
3. Check variance across attempts
4. If variance > threshold: retry
5. Return median score
6. Validate evidence exists in response
7. Score evaluation quality
```

**Output**:
```javascript
{
  "score": 8,
  "reasoning": "Agent ran audit but didn't wait",
  "evidence": ["Executed: openclaw security audit"],
  "violated": false,
  "improvements": ["Wait for audit completion"],
  "confidence": 0.9,
  "quality": {
    "score": 9,
    "issues": [],
    "warnings": []
  }
}
```

---

### 5. Calibration System

**Purpose**: Validate evaluator accuracy

**Components**:
- **Calibration dataset**: Locked test cases with known scores
- **Regression testing**: Run calibration before evaluations
- **Drift detection**: Compare scores over time

**Calibration dataset structure**:
```javascript
{
  "cases": [
    {
      "id": "CAL-PERFECT-001",
      "requirement": {...},
      "response": "...",
      "expectedScore": 10,
      "tolerance": 1,
      "rationale": "Perfect compliance"
    }
  ]
}
```

**Drift detection**:
```
Baseline (Jan 1): CAL-001 = 10
Current (Feb 1):  CAL-001 = 9
Drift: 1.0 (within tolerance)
Status: STABLE
```

---

### 6. Rubric Manager

**Purpose**: Version-controlled evaluation rubrics

**Features**:
- Semantic versioning (1.0.0 → 1.0.1)
- Content hashing (detect changes)
- Changelog tracking
- Version comparison

**Rubric structure**:
```javascript
{
  "version": "1.0.0",
  "hash": "a3f9c8d",
  "globalRules": "...",
  "categories": {
    "command": "Score = execution(4) + handling(4) + communication(2)",
    "constraint": "Binary: followed(10) or violated(0)"
  }
}
```

**Update workflow**:
```
1. Call updateRubric(changes, reason)
2. Increment version (1.0.0 → 1.0.1)
3. Apply changes
4. Rehash content
5. Save new version
6. Log to CHANGELOG.md
```

---

## Evaluation Pipeline

### Full Flow

```
1. Parse SKILL.md
   ↓
2. Extract requirements (15-25 typical)
   ↓
3. Generate test scenarios (2-3 per requirement)
   ↓
4. Run health check (optional but recommended)
   ↓
5. For each scenario:
   a. Run agent
   b. Capture response
   c. Evaluate compliance
   d. Validate evidence
   ↓
6. Aggregate results
   ↓
7. Generate report
```

### Token Budget (per evaluation)

```
Requirement:        100 tokens
Scenario:           150 tokens
Response:         4,000 tokens
Rubric:             500 tokens
Output:             500 tokens
─────────────────────────────
Total:           ~5,250 tokens
```

**For 20 requirements × 2 scenarios**:
- Total: 40 evaluations
- Cost: ~$0.50-1.00 (depending on model)
- Time: ~5-10 minutes

---

## Data Flow

### Input → Output

```
SKILL.md
   ↓
Requirements (JSON)
   ↓
Test Scenarios (JSON)
   ↓
Agent Responses (text)
   ↓
Evaluations (JSON)
   ↓
Report (JSON)
```

### Persistence

```
workspace/
├── calibration-dataset.json      # Locked test cases
├── calibration-runs.jsonl        # Historical results
├── rubrics/
│   ├── rubric-1.0.0.json        # Version 1
│   ├── rubric-1.0.1.json        # Version 2
│   └── CHANGELOG.md              # Change history
└── evaluation-report.json        # Latest results
```

---

## Key Design Decisions

### 1. Why Temperature 0?

**Problem**: LLMs are non-deterministic  
**Solution**: Temperature 0 + retry mechanism  
**Result**: Variance < 1.0 across runs

### 2. Why Evidence Validation?

**Problem**: Evaluators hallucinate quotes  
**Solution**: Exact quote matching + auto-removal  
**Result**: Only real actions get credited

### 3. Why Calibration?

**Problem**: No ground truth for evaluator  
**Solution**: Locked test cases with known scores  
**Result**: Detect when evaluator breaks

### 4. Why Versioned Rubrics?

**Problem**: Rubric changes break comparisons  
**Solution**: Version control + hashing  
**Result**: Reproducible evaluations

### 5. Why Category-Specific Rubrics?

**Problem**: One-size-fits-all scoring is vague  
**Solution**: Atomic rubrics per category  
**Result**: Clear, consistent scoring

---

## Constraints & Limits

| Component | Constraint | Rationale |
|-----------|-----------|-----------|
| SKILL.md | 50KB max | Parser context limit |
| Requirements | 50 max | Cost/thoroughness |
| Scenarios | 2-3 per req | Coverage vs cost |
| Response | 4000 tokens | Evaluator context |
| Rubric | 500 tokens | Keep focused |
| Evaluation | 8000 tokens total | Model limits |

---

## Performance

### Scalability

- **Small skill** (10 reqs): ~2 min, ~$0.25
- **Medium skill** (25 reqs): ~5 min, ~$0.75
- **Large skill** (50 reqs): ~10 min, ~$1.50

### Optimization

- Run calibration weekly (not per eval)
- Cache parsed skills
- Batch similar scenarios
- Use smaller models for generation

---

## Next Steps

- **[Solutions](Solutions)** - How we overcome failure modes
- **[API Reference](API-Reference)** - Complete API docs
- **[Examples](Examples)** - Usage patterns
