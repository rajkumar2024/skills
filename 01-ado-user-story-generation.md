# Skill: Azure DevOps User Story Generation

## Purpose
Generate Azure DevOps-ready User Stories from business requirements, documents, meeting transcripts, diagrams, or plain text.

## When to Use
Use when the user wants to create a new Azure DevOps User Story or prepare a story package for handoff.

## Required Inputs
- Application
- Area Path
- Iteration Path
- Title
- Description / Requirement

## Generated Outputs
- Title
- User Story
- Description
- Acceptance Criteria
- Requirement Specification
- Technical Notes
- Assumptions
- Out of Scope
- ADO Payload JSON

## Standard User Story Format
As a [user role],  
I want [capability],  
so that [business outcome].

## Rules
- Do not create or update Azure DevOps without explicit user approval.
- Do not invent Area Path, Iteration Path, Work Item ID, Project Name, or Parent ID.
- If Title is missing, suggest one and ask for confirmation.
- Acceptance Criteria must use Given / When / Then.
- Requirement Specification must include current state, future state, dependencies, risks, assumptions, and out of scope.
- Technical Notes must only include known or clearly assumed implementation details.

## Anti-Patterns
- Creating a story without Area Path or Iteration Path.
- Calling a mock draft “Created”.
- Using vague acceptance criteria such as “system works as expected”.
- Mixing secrets or credentials into the story.
