# Validation Checklist

## Purpose
This document provides structured checkpoints for human validation throughout the AI-DLC process. Each checkpoint ensures AI-generated artifacts meet requirements before proceeding.

---

## Inception Phase Validation

### Requirements Document Review
**Human validates**:
- [ ] Business objectives are accurately captured
- [ ] All major use cases are documented
- [ ] Functional requirements are clear and complete
- [ ] Non-functional requirements are specified
- [ ] Constraints are identified
- [ ] Out-of-scope items are documented
- [ ] Success criteria are measurable
- [ ] No ambiguities remain
- [ ] Nothing important is missing

**Action**: ✅ Approve / ❌ Request changes / 💬 Ask questions

---

### Architecture Design Review
**Human validates**:
- [ ] Technology stack is appropriate
- [ ] Architecture matches problem complexity
- [ ] Design patterns are suitable
- [ ] Error handling strategy is sound
- [ ] Testing approach is adequate
- [ ] Deployment model is feasible
- [ ] Security considerations addressed
- [ ] Performance requirements can be met
- [ ] Trade-offs are acceptable

**Action**: ✅ Approve / ❌ Request changes / 💬 Ask questions

---

### Tool/Resource Specifications Review
**Human validates**:
- [ ] Tool purposes are clear
- [ ] Input schemas are correct
- [ ] Output formats are appropriate
- [ ] Error cases are covered
- [ ] Naming is intuitive
- [ ] Specifications match intent
- [ ] Edge cases are considered

**Action**: ✅ Approve / ❌ Request changes / 💬 Ask questions

---

### Inception Phase Complete
**Human confirms**:
- [ ] All specifications approved
- [ ] All questions resolved
- [ ] Ready to begin construction
- [ ] Risks understood and accepted

**Decision**: ✅ Proceed to Construction / ⏸️ Pause for more planning

---

## Construction Phase Validation

### Checkpoint 1: Project Structure
**Human validates**:
- [ ] Directory structure is logical
- [ ] Dependencies are appropriate
- [ ] Configuration approach is sound
- [ ] No security concerns with dependencies
- [ ] Build/run scripts work correctly

**Action**: ✅ Approve / ❌ Request changes

---

### Checkpoint 2: Core Framework
**Human validates**:
- [ ] Server initialization works
- [ ] MCP protocol handling is correct
- [ ] Error handling is appropriate
- [ ] Logging is adequate
- [ ] Configuration management works

**Action**: ✅ Approve / ❌ Request changes

---

### Checkpoint 3: First Tool Implementation
**Human validates** (pattern for all tools):
- [ ] Code is readable and maintainable
- [ ] Business logic is correct
- [ ] Error handling is appropriate
- [ ] Input validation works
- [ ] Output format is correct
- [ ] Tests are comprehensive
- [ ] Documentation is clear

**Action**: ✅ Approve pattern for all tools / ❌ Request changes

---

### Checkpoint 4: Each Tool Implementation
**Human validates** (quick review):
- [ ] Tool works as specified
- [ ] Tests pass
- [ ] Error cases handled
- [ ] Documentation complete

**Action**: ✅ Approve / ❌ Request changes

---

### Checkpoint 5: Integration Complete
**Human validates**:
- [ ] All tools/resources work together
- [ ] Integration tests pass
- [ ] End-to-end workflows function
- [ ] Error handling works across components
- [ ] Performance is acceptable

**Action**: ✅ Approve / ❌ Request changes

---

### Checkpoint 6: Construction Complete
**Human validates**:
- [ ] All requirements implemented
- [ ] All tests pass (unit + integration)
- [ ] Code quality is satisfactory
- [ ] Documentation is complete
- [ ] No critical issues remain
- [ ] Ready for deployment

**Decision**: ✅ Proceed to Operations / ⏸️ Address remaining issues

---

## Operations Phase Validation

### Pre-Deployment Validation
**Human validates**:
- [ ] Deployment guide is clear
- [ ] Configuration is correct
- [ ] Dependencies are ready
- [ ] Rollback plan exists
- [ ] Smoke tests are defined
- [ ] Monitoring is set up
- [ ] Documentation is ready

**Decision**: ✅ Approve deployment / ⏸️ Not ready yet

---

### Deployment Validation
**Human validates** (during deployment):
- [ ] Each step executes correctly
- [ ] Expected outputs observed
- [ ] No errors encountered
- [ ] System is responding

**Action**: ✅ Continue / 🔄 Rollback

---

### Post-Deployment Validation
**Human validates**:
- [ ] System is running
- [ ] All tools are accessible
- [ ] Smoke tests pass
- [ ] Logs show normal operation
- [ ] Performance is acceptable
- [ ] No errors in monitoring

**Decision**: ✅ Deployment successful / 🔄 Rollback needed

---

### Maintenance Change Validation
**Human validates** (for each maintenance change):
- [ ] Change is necessary
- [ ] Proposed solution is appropriate
- [ ] Risks are acceptable
- [ ] Testing is adequate
- [ ] Documentation updated

**Action**: ✅ Approve change / ❌ Reject / 💬 Request alternative

---

### Incident Fix Validation
**Human validates** (for bug fixes):
- [ ] Root cause correctly identified
- [ ] Fix resolves the issue
- [ ] No new issues introduced
- [ ] Tests added to prevent regression
- [ ] Documentation updated

**Action**: ✅ Approve fix / ❌ Request different approach

---

## Quick Decision Guide

### When to Approve ✅
- Artifact meets all requirements
- No significant concerns
- Quality is acceptable
- Ready to proceed

### When to Request Changes ❌
- Requirements not met
- Quality below standards
- Better approach exists
- Issues need resolution

### When to Ask Questions 💬
- Something unclear
- Need more context
- Want to explore alternatives
- Understand trade-offs

### When to Pause ⏸️
- Major concerns exist
- Requirements need revision
- More planning needed
- External blockers

---

## Validation Response Format

### For AI to Process Feedback

**Approval**:
```
✅ Approved. [Optional: specific praise or notes]
```

**Request Changes**:
```
❌ Changes needed:
1. [Specific issue and desired change]
2. [Specific issue and desired change]
...
```

**Questions**:
```
💬 Questions:
1. [Specific question]
2. [Specific question]
...
```

**Partial Approval**:
```
✅ Approved with modifications:
1. Change [X] to [Y]
2. Add [Z]
Otherwise looks good.
```

---

## Validation Best Practices

### For Humans

1. **Review promptly** - Don't block AI progress unnecessarily
2. **Be specific** - Vague feedback leads to iteration
3. **Ask questions** - When unclear, ask rather than assume
4. **Test hands-on** - Try the code, don't just read it
5. **Check against specs** - Validate against original requirements
6. **Consider edge cases** - Think about what could go wrong
7. **Document decisions** - Record why you approved/rejected

### For AI

1. **Wait for explicit approval** - Never assume approval
2. **Present clearly** - Make it easy for humans to review
3. **Highlight key points** - Draw attention to important decisions
4. **Provide context** - Explain reasoning and trade-offs
5. **Make it testable** - Provide ways to validate quickly
6. **Document checkpoints** - Log all validation points
7. **Handle feedback gracefully** - Iterate based on feedback

---

## Notes

- Validation is not a formality—it's a core part of AI-DLC
- Fast, frequent validation is better than slow, infrequent validation
- Trust builds over time—early phases may need more scrutiny
- Not every line of code needs validation—focus on critical decisions
- Good artifacts make validation faster and easier

