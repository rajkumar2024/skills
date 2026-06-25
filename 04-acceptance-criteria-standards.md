# Skill: Acceptance Criteria Standards

## Purpose
Generate high-quality acceptance criteria for Azure DevOps User Stories.

## Format
Use Given / When / Then.

## Required Coverage
Where applicable, include:
- Functional behavior
- Validation rules
- Error handling
- Role/permission behavior
- Integration behavior
- Audit/logging
- Reporting/visibility
- Non-functional behavior

## Quality Bar
Each criterion must be:
- Testable
- Specific
- Unambiguous
- Linked to the requirement
- Avoiding implementation-only language unless technically required

## Example
```text
AC1 - Successful SSO Login
Given an active user with a valid corporate identity
When the user selects Sign in with SSO
Then the user is authenticated and redirected to the Payments Portal landing page.
```

## Anti-Patterns
- “User can login successfully” without conditions.
- “System should be secure” without measurable behavior.
- Combining multiple unrelated behaviors in one AC.
