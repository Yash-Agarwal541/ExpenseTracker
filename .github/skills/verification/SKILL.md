---
name: verification
description: Testing knowledge and guidelines for validating Expense Tracker functionality against approved acceptance criteria.
---

# Verification Skill

## 1. Test Analysis
- Understand functional requirements and acceptance criteria.
- Convert acceptance criteria into clear, testable scenarios.
- Identify positive, negative, boundary, and edge cases.
- Maintain traceability between requirements and test cases.

## 2. Functional Testing
- Verify CRUD operations: create, read, update, and delete.
- Validate input fields, required values, and invalid inputs.
- Verify filtering behavior and displayed results.
- Check application behavior for empty and populated states.

## 3. LocalStorage Testing
- Verify data is saved and retrieved correctly.
- Check data persistence after page refresh.
- Validate behavior when storage is empty, invalid, or corrupted.
- Ensure updates and deletions are reflected in stored data.

## 4. Test Execution and Defect Reporting
- Define expected results before executing test cases.
- Record actual results based on observed application behavior.
- Capture reproducible steps and supporting evidence for defects.
- Distinguish failed, blocked, and unexecuted tests.
- Never report unexecuted tests as passed.

## 5. Regression and Quality
- Verify existing functionality after changes.
- Check for unintended side effects across related features.
- Assess coverage against approved acceptance criteria.
- Report gaps and risks without inventing defects.
- Do not modify application code during verification.