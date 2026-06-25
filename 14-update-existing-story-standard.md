# Skill: Update Existing Story Standard

## Purpose
Safely update an existing Azure DevOps User Story.

## Required Inputs
- Existing ADO Work Item ID
- Description of required change

## Workflow
1. Fetch existing work item.
2. Summarize current content.
3. Identify requested changes.
4. Produce proposed updated content.
5. Show before/after or summary of changes.
6. Ask for explicit approval.
7. Update only after approval.

## Rules
- Preserve existing content unless user asks to replace.
- Do not overwrite Acceptance Criteria without showing changes.
- Do not change Area Path, Iteration Path, Assigned To, Priority, or Parent unless requested.
- If field data is missing from MCP response, state it.
