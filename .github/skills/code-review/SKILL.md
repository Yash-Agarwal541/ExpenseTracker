---
name: code-review
description: Reviews application code for bugs, overlooked scenarios, security issues, and maintainability.
---

# Code Review Skill

## Must Follow
- Prompt: `.github/prompts/code-review.prompt.md`
- Shared instructions: `.github/copilot-instructions.md`
- Coding standards: `.github/instructions/coding-standards.instructions.md`
- Documentation: `.github/instructions/documentation.instructions.md`

## Review Approach

Before reviewing the code, take some time to understand how the application works and what the developer is trying to achieve. Don't just look for mistakes in individual lines; try to understand the complete flow and how different parts of the application depend on each other.

1. **Understand the implementation:** Read the approved requirements and check whether the implemented features match the expected behavior.

2. **Check normal scenarios:** See whether everything works as expected when users enter valid information and perform normal actions.

3. **Think beyond normal usage:** Consider what might happen when users leave fields empty, enter invalid values, add duplicate expenses, or perform unexpected actions.

4. **Look for edge cases:** Pay attention to zero or negative amounts, unusually large values, empty expense lists, invalid dates, and unexpected LocalStorage data.

5. **Review code quality:** Check whether the code is easy to understand and maintain. Look for repeated logic, unnecessary complexity, and unclear function or variable names.

6. **Check reliability and security:** Make sure input validation, error handling, data storage, and DOM operations are handled safely.

7. **Use your own judgment:** Don't assume everything is correct just because the normal scenarios work. Think about what could go wrong in real usage, but don't treat every coding preference as a defect.

## Reporting Findings

Whenever you find something suspicious, investigate it before reporting it. Explain what is happening, where it occurs, why it matters, and how it can be improved.

- Include the affected file and relevant code location.
- Explain expected versus actual behavior.
- Assign an appropriate severity.
- Separate confirmed bugs, possible risks, and improvement suggestions.

## Documentation
1. Update `docs/code-review.md` with review findings and recommendations.
2. Update `docs/agent-reports/code-review-agent-report.md` with the review summary and execution status.

## Rules
- Follow approved requirements and project scope.
- Do not modify application code or Jira issues.
- Never report assumptions as confirmed defects.
- Do not claim tests were executed if they were not.
- Update both documents before completing the review.
- Share findings with the Orchestrator and wait for human approval.
