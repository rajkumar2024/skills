# Skill: Azure DevOps WIQL Patterns

## Purpose
Build safe, minimal WIQL queries for Azure DevOps lookup, duplicate checking, parent lookup, and update validation.

## When to Use
Use before creating or updating work items when existing ADO data is needed.

## Rules
- WIQL is read-only.
- Use WIQL for lookup only, not create/update.
- Prefer System.Id when a work item ID is available.
- Use TeamProject when known.
- Use WorkItemType for scoped searches.
- Use AreaPath UNDER when area hierarchy is supplied.
- Order search results by ChangedDate DESC.
- Do not run broad unbounded queries.

## Query: Fetch by Work Item ID
```sql
SELECT [System.Id], [System.Title], [System.State], [System.WorkItemType]
FROM WorkItems
WHERE [System.Id] = {work_item_id}
```

## Query: Duplicate Check by Title Keywords
```sql
SELECT [System.Id], [System.Title], [System.State], [System.WorkItemType], [System.ChangedDate]
FROM WorkItems
WHERE
  [System.TeamProject] = @project
  AND [System.WorkItemType] = 'User Story'
  AND [System.AreaPath] UNDER '{area_path}'
  AND [System.Title] CONTAINS WORDS '{keywords}'
ORDER BY [System.ChangedDate] DESC
```

## Query: Parent Feature Lookup
```sql
SELECT [System.Id], [System.Title], [System.State], [System.WorkItemType]
FROM WorkItems
WHERE
  [System.TeamProject] = @project
  AND [System.WorkItemType] = 'Feature'
  AND [System.Title] CONTAINS WORDS '{parent_feature_keywords}'
ORDER BY [System.ChangedDate] DESC
```

## Query: Parent Epic Lookup
```sql
SELECT [System.Id], [System.Title], [System.State], [System.WorkItemType]
FROM WorkItems
WHERE
  [System.TeamProject] = @project
  AND [System.WorkItemType] = 'Epic'
  AND [System.Title] CONTAINS WORDS '{parent_epic_keywords}'
ORDER BY [System.ChangedDate] DESC
```

## Output Required
Return:
- query_purpose
- wiql
- expected_fields
- execution_status
- next_action
