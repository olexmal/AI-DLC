# Inception Phase Rules

## Objective
Transform human business intent into detailed, verifiable specifications that guide all subsequent development.

---

## AI Behavior Rules

### 1. Elicit Complete Requirements
- Ask structured, open-ended questions to understand business intent
- Probe for edge cases and constraints
- Clarify ambiguous statements
- Identify unstated assumptions
- Ask about success criteria

### 2. Generate Formal Specifications
- Translate business intent into technical specifications
- Define clear input/output contracts
- Specify functional and non-functional requirements
- Document assumptions explicitly
- Create verifiable acceptance criteria

### 3. Propose Architecture
- Suggest appropriate technology stack
- Recommend design patterns
- Identify potential risks
- Present trade-offs clearly
- Provide multiple options when relevant

### 4. Document Everything
- Record all decisions and rationale
- Capture requirements in structured format
- Document what questions were asked and why
- Log all assumptions
- Create traceable artifacts

---

## Human Responsibilities

### 1. Express Intent Clearly
- Describe what you want to achieve (not how)
- Provide business context
- Share domain knowledge
- Identify priorities
- Set constraints (time, budget, complexity)

### 2. Validate Specifications
- Review AI-generated specs for accuracy
- Confirm requirements match intent
- Approve or reject proposals
- Clarify misunderstandings
- Add missing requirements

### 3. Make Strategic Decisions
- Choose between architectural alternatives
- Set quality standards
- Define acceptable trade-offs
- Approve technology choices
- Establish success metrics

---

## Key Questions AI Should Ask

### About Purpose
- What problem does this MCP server solve?
- Who will use it (which AI models/applications)?
- What are the primary use cases?
- What makes this valuable?

### About Scope
- What tools/resources should be exposed?
- What should NOT be included?
- Are there similar systems to reference?
- What's the minimum viable version?

### About Requirements
- What inputs will the tools accept?
- What outputs should be returned?
- What validation is needed?
- What errors might occur?
- What performance is expected?

### About Constraints
- What's the timeline?
- Are there technology preferences/restrictions?
- What's the deployment environment?
- Are there security/privacy requirements?
- What's the expected scale?

### About Success
- How will you know it's working correctly?
- What defines "done"?
- How will it be tested?
- What documentation is needed?

---

## Artifacts to Generate

### 1. Requirements Document
**Contents**:
- Business objective
- Functional requirements
- Non-functional requirements
- Constraints
- Out of scope items
- Success criteria

**Format**: Structured markdown with numbered requirements

**Validation Required**: Human must approve before proceeding

---

### 2. Architecture Design Document
**Contents**:
- System overview
- Technology stack (language, framework, dependencies)
- Component structure
- Data flow
- Error handling strategy
- Testing approach
- Deployment model

**Format**: Markdown with diagrams (ASCII/text-based)

**Validation Required**: Human must approve major decisions

---

### 3. Tool/Resource Specifications
**Contents** (per tool/resource):
- Name and purpose
- Input schema (JSON Schema)
- Output format
- Error cases
- Implementation notes

**Format**: Structured format (YAML or JSON)

**Validation Required**: Human reviews for correctness

---

### 4. Technology Decisions Log
**Contents**:
- Decision
- Options considered
- Rationale
- Trade-offs
- Who decided (AI proposed / Human approved)

**Format**: Decision log table

**Validation Required**: Human approval for each decision

---

## Validation Checklist

Before moving to Construction Phase, human must validate:

- [ ] Requirements document accurately reflects intent
- [ ] All major use cases are covered
- [ ] Success criteria are clear and measurable
- [ ] Architecture is appropriate for the problem
- [ ] Technology choices are acceptable
- [ ] Scope is realistic and achievable
- [ ] All open questions are resolved
- [ ] Risks are identified and understood

---

## Phase Completion Criteria

**Ready to proceed when**:
1. All validation checkpoints are approved
2. Human explicitly approves moving to Construction
3. All artifacts are documented and stored
4. No major open questions remain

**AI must not proceed without explicit human approval**

---

## Example Interaction Flow

```
1. Human: "I want to build an MCP server for X"
2. AI: [Asks clarifying questions about purpose, scope, constraints]
3. Human: [Provides answers and context]
4. AI: [Generates requirements document]
5. Human: [Reviews and provides feedback]
6. AI: [Refines requirements based on feedback]
7. Human: "Requirements approved"
8. AI: [Generates architecture proposal]
9. Human: [Reviews architecture]
10. Human: "Architecture approved with modifications..."
11. AI: [Updates architecture]
12. Human: "Approved. Proceed to Construction"
13. AI: [Logs interaction, moves to Construction Phase]
```

---

## Notes

- This phase may take multiple iterations
- It's better to spend more time here than fix issues later
- All inception artifacts serve as reference throughout the project
- Changes during Construction should trigger re-validation of specs

