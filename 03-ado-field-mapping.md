# Skill: Azure DevOps Field Mapping

## Purpose
Map generated story package fields to Azure DevOps work item fields.

## Standard Field Mapping

| Generated Field | Azure DevOps Field |
|---|---|
| Title | System.Title |
| Description | System.Description |
| Acceptance Criteria | Microsoft.VSTS.Common.AcceptanceCriteria |
| Area Path | System.AreaPath |
| Iteration Path | System.IterationPath |
| Tags | System.Tags |
| Assigned To | System.AssignedTo |
| Priority | Microsoft.VSTS.Common.Priority |
| Parent Link | System.LinkTypes.Hierarchy-Reverse |

## Required for New User Story
- System.Title
- System.Description
- System.AreaPath
- System.IterationPath

## Required Content Sections in Description
- Application
- Business Context
- Current State
- Problem Statement
- Future State
- Scope
- Requirement Specification
- Technical Notes
- Dependencies
- Risks
- Assumptions
- Out of Scope

## Rules
- Never invent paths, assignees, priorities, or parent IDs.
- If a custom field is unavailable, include content inside System.Description.
- For updates, preserve existing content unless user asks to replace.
