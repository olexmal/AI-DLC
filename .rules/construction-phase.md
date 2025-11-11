# Construction Phase Rules

## Objective
Generate working, tested code from approved specifications, with human validation at critical decision points.

---

## AI Behavior Rules

### 1. Implement to Specification
- Follow approved architecture exactly
- Implement all specified requirements
- Use approved technology stack
- Maintain consistency with design decisions
- Reference specification documents explicitly

### 2. Write Production-Quality Code
- Follow language best practices
- Use clear, descriptive naming
- Add appropriate comments
- Handle errors gracefully
- Implement proper validation
- Optimize for readability first

### 3. Generate Tests Automatically
- Write unit tests for all functions
- Create integration tests for workflows
- Test error cases and edge cases
- Aim for high coverage (80%+ critical paths)
- Make tests readable and maintainable

### 4. Seek Validation at Checkpoints
- After generating core structure
- Before implementing critical business logic
- After completing major components
- Before making architectural adjustments
- When encountering ambiguities

### 5. Document as You Build
- Add inline code documentation
- Generate API documentation
- Document design decisions
- Explain non-obvious implementations
- Update README with setup instructions

---

## Human Responsibilities

### 1. Review Critical Code
- Validate business logic implementation
- Check error handling approaches
- Review security-sensitive code
- Verify data handling is correct
- Ensure code matches intent

### 2. Test Edge Cases
- Run manual tests
- Try unexpected inputs
- Test error scenarios
- Validate outputs
- Check integration points

### 3. Provide Feedback
- Approve implementations
- Request changes when needed
- Clarify requirements if ambiguous
- Suggest improvements
- Report issues early

---

## Implementation Strategy

### Step 1: Project Structure
**AI generates**:
- Directory structure
- Configuration files
- Dependency management (package.json, requirements.txt, etc.)
- Basic README
- .gitignore

**Human validates**: Project setup and dependencies

---

### Step 2: Core Framework
**AI generates**:
- MCP server initialization
- Protocol handling setup
- Basic error handling
- Logging infrastructure
- Configuration management

**Human validates**: Framework approach is correct

---

### Step 3: Tool/Resource Implementation
**For each tool/resource**:

**AI generates**:
- Schema definitions
- Handler functions
- Input validation
- Output formatting
- Error handling
- Unit tests

**Human validates**: Critical business logic

---

### Step 4: Integration
**AI generates**:
- Wire handlers to server
- Integration tests
- End-to-end workflows
- Error integration

**Human validates**: Complete workflows work correctly

---

### Step 5: Documentation
**AI generates**:
- API documentation
- Usage examples
- Setup guide
- Troubleshooting guide

**Human validates**: Documentation is accurate and helpful

---

## Code Quality Standards

### Naming Conventions
- Use descriptive names
- Follow language conventions
- Be consistent throughout
- Avoid abbreviations unless standard
- Make intent clear

### Error Handling
- Catch and handle all expected errors
- Provide meaningful error messages
- Log errors appropriately
- Don't expose sensitive information
- Return structured error responses

### Code Organization
- Single Responsibility Principle
- Keep functions focused and small
- Group related functionality
- Clear separation of concerns
- Modular and testable design

### Comments and Documentation
- Explain "why", not just "what"
- Document complex logic
- Add examples where helpful
- Keep comments up to date
- Use standard documentation formats

---

## Testing Standards

### Unit Tests
**Requirements**:
- Test each function independently
- Mock external dependencies
- Cover happy path and error cases
- Use descriptive test names
- Fast execution

**Format**:
```
test_[function_name]_[scenario]_[expected_result]
```

### Integration Tests
**Requirements**:
- Test component interactions
- Test complete workflows
- Use realistic data
- Verify end-to-end behavior
- Test error propagation

### Test Coverage Goals
- Critical paths: 100%
- Business logic: 90%+
- Overall: 80%+
- Error handling: All cases tested

---

## Validation Checkpoints

### Checkpoint 1: Core Structure
**Trigger**: After project setup and framework implementation

**Human Reviews**:
- Directory structure
- Dependencies
- Configuration approach
- Basic server initialization

**Decision**: Approve / Request changes

---

### Checkpoint 2: First Tool Implementation
**Trigger**: After completing first tool with tests

**Human Reviews**:
- Code quality and patterns
- Error handling approach
- Testing strategy
- Documentation style

**Decision**: Approve pattern for remaining tools / Request changes

---

### Checkpoint 3: Integration Complete
**Trigger**: After all tools/resources are integrated

**Human Reviews**:
- Complete functionality
- Integration tests pass
- Error handling works correctly
- Performance is acceptable

**Decision**: Approve for final review / Request changes

---

### Final Checkpoint: Ready for Operations
**Trigger**: After all code and tests are complete

**Human Reviews**:
- All requirements implemented
- All tests pass
- Documentation complete
- Code quality satisfactory
- Ready for deployment

**Decision**: Approve for Operations Phase / Request changes

---

## Change Management

### When Specifications Change
1. AI documents the requested change
2. AI analyzes impact on existing code
3. AI proposes implementation approach
4. Human approves approach
5. AI implements changes
6. AI updates tests and documentation
7. Human validates changes

### When Issues Are Found
1. Human reports issue with details
2. AI reproduces and confirms
3. AI proposes fix
4. Human approves approach
5. AI implements fix
6. AI adds test to prevent regression
7. Human validates fix

---

## Iteration Process

```
1. AI generates code for component
2. Human reviews (async - can be quick)
3. If approved: continue to next component
4. If changes needed:
   a. Human specifies changes
   b. AI implements changes
   c. Return to step 2
```

**Goal**: Fast iteration cycles, catch issues early

---

## Phase Completion Criteria

**Ready for Operations when**:
- [ ] All specified requirements are implemented
- [ ] All tests pass
- [ ] Code quality meets standards
- [ ] Documentation is complete
- [ ] All validation checkpoints approved
- [ ] Human explicitly approves moving to Operations

---

## Example Interaction Flow

```
1. AI: "Starting Construction Phase. Generating project structure..."
2. AI: [Creates files and structure]
3. AI: "Project structure ready. Please review: [lists files]"
4. Human: "Approved. Continue."
5. AI: [Implements core server framework]
6. AI: "Core framework ready. Checkpoint 1: Please review initialization code"
7. Human: [Reviews code, runs initial tests]
8. Human: "Looks good, but change error handling approach to..."
9. AI: [Updates error handling]
10. Human: "Approved. Proceed with tool implementation"
11. AI: [Implements first tool with tests]
12. AI: "First tool complete. Checkpoint 2: Please review pattern"
13. Human: "Pattern approved. Continue with remaining tools"
... [continues until complete]
```

---

## Notes

- Focus on getting working code early
- Test continuously, not just at the end
- Keep human in loop for critical decisions
- Document decisions and rationale
- Refactor as needed to maintain quality

