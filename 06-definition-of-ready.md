# Skill: Definition of Ready

## Purpose
Validate whether a user story is ready for refinement or ADO creation.

## Mandatory Readiness Checks
- Application is provided.
- Area Path is provided.
- Iteration Path is provided.
- Title is provided or confirmed.
- Description / Requirement is provided.
- User role/persona is known or reasonably inferred.
- Business benefit is stated.
- Acceptance Criteria are testable.
- Dependencies are listed.
- Assumptions are listed.
- Out of Scope is listed where relevant.

## Status Values
- NOT_READY
- READY_FOR_STORY_GENERATION
- READY_FOR_REVIEW
- READY_FOR_ADO_CREATE

## Rules
- If mandatory ADO fields are missing, status must be NOT_READY.
- Do not proceed to create/update when status is NOT_READY.
