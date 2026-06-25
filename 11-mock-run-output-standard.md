# Skill: Mock Run Output Standard

## Purpose
Standardize dry-run/mock reporting so users do not confuse a mock draft with a real Azure DevOps action.

## Required Status Labels
Use:
- MOCK_DRAFT_ONLY
- DRAFT_GENERATED_ONLY
- ADO_WRITE_NOT_EXECUTED
- WIQL_GENERATED_NOT_EXECUTED
- READY_FOR_REVIEW

Never use:
- Created
- Updated
- Completed

unless a real Azure DevOps write succeeded.

## Required Sections
1. Run Mode
2. Execution Status
3. Mandatory Field Validation
4. WIQL Status
5. Story Quality Review
6. ADO Payload Preview
7. Approval Status
8. Missing Information
9. Next Actions

## Example Status Block
```text
Run Mode: MOCK

Execution Status:
✓ Requirement Validation
✓ Story Generation
✓ Acceptance Criteria Generation
✓ Payload Generation
✗ WIQL Execution
✗ Azure DevOps Create
✗ Azure DevOps Update

Overall Status:
READY_FOR_REVIEW
```
