# Skill: Duplicate Check and Parent Linking

## Purpose
Prevent duplicate stories and support linking to parent Feature/Epic.

## Duplicate Check Rules
- Run before creating a new story when ADO access is available.
- Search by title keywords, application, area path, and work item type.
- Present likely matches before creating.
- Do not block creation automatically unless duplicate confidence is high.

## Parent Linking Rules
- If parent ID is provided, validate it exists.
- If parent title is provided, run parent lookup WIQL.
- If multiple parent candidates exist, ask user to choose.
- Do not invent parent links.

## Output
- duplicate_check_status
- duplicate_candidates
- parent_link_status
- parent_candidates
- recommended_next_action
