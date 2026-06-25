# Skill: ADO Payload Export Standard

## Purpose
Export a handoff-ready JSON payload for Azure DevOps create/update.

## When to Use
Use when the user asks:
- Export payload
- Export JSON
- Export handoff
- READY_FOR_ADO_PROCESSING
- ADO-ready payload

## Required JSON Shape
```json
{
  "metadata": {
    "run_mode": "MOCK | REAL",
    "status": "READY_FOR_REVIEW | READY_FOR_ADO_CREATE | ADO_CREATE_SUCCESS | ADO_UPDATE_SUCCESS",
    "action_type": "CREATE | UPDATE",
    "application": "",
    "approval_status": "PENDING | APPROVED | NOT_REQUIRED"
  },
  "ado_fields": {
    "System.Title": "",
    "System.AreaPath": "",
    "System.IterationPath": "",
    "System.Description": "",
    "Microsoft.VSTS.Common.AcceptanceCriteria": "",
    "System.Tags": [],
    "System.AssignedTo": null,
    "Microsoft.VSTS.Common.Priority": null
  },
  "story_package": {
    "user_story": "",
    "requirement_specification": "",
    "technical_notes": "",
    "dependencies": [],
    "risks": [],
    "assumptions": [],
    "out_of_scope": []
  },
  "wiql": {
    "status": "GENERATED_NOT_EXECUTED | EXECUTED | NOT_REQUIRED",
    "purpose": "",
    "query": ""
  },
  "parent_link": {
    "parent_work_item_id": null,
    "link_type": "System.LinkTypes.Hierarchy-Reverse"
  }
}
```

## Rules
- If user asks for export, output the JSON immediately.
- Do not ask again whether to export.
- Do not include secrets.
