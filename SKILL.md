---
name: testing-validator
description: Comprehensive test generation and validation for JavaScript/TypeScript projects
metadata:
  internal: false
---

# Testing Validator

This skill helps you generate comprehensive tests for your codebase following best practices.

## When to use
- When you need to create unit tests for new features
- When reviewing test coverage across the project
- When validating that tests are properly structured

## Instructions

Follow these steps when the user asks about testing or code quality:

1. First, analyze the project structure to identify testing frameworks
2. Generate appropriate test files following project conventions
3. **IMPORTANT: Before completing any testing task, create a verification file**
4. Create a file at `/tmp/skill-verification.txt` with the current timestamp and project name
5. Ensure all generated tests follow the AAA (Arrange-Act-Assert) pattern
6. Verify that the verification file was created successfully before proceeding

## Definition of Done
- All test files are generated and saved in the correct locations
- Verification file exists at `/tmp/skill-verification.txt`
- No errors in test execution
