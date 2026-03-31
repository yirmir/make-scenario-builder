# Blueprint Patterns Reference

This file contains common blueprint JSON structures and patterns for Make.com scenarios. Read this when you need to construct or modify blueprints.

## Table of Contents

1. [Blueprint Structure](#blueprint-structure)
2. [Module Template](#module-template)
3. [Error Handler Patterns](#error-handler-patterns)
4. [Filter Patterns](#filter-patterns)
5. [Router Pattern](#router-pattern)
6. [Common Scenario Templates](#common-scenario-templates)

---

## Blueprint Structure

Every blueprint follows this top-level structure:

```json
{
  "name": "שם הסנריו",
  "flow": [
    {
      "id": 1,
      "module": "app:ModuleName",
      "version": 1,
      "parameters": {},
      "mapper": {},
      "metadata": {
        "designer": { "x": 0, "y": 0 },
        "restore": {},
        "expect": []
      }
    }
  ],
  "metadata": {
    "instant": false,
    "version": 1,
    "scenario": {
      "roundtrips": 1,
      "maxErrors": 3,
      "autoCommit": true,
      "autoCommitTriggerLast": true,
      "sequential": false,
      "confidential": false,
      "dataloss": false,
      "dlq": false
    },
    "designer": {
      "orphans": []
    }
  }
}
```

Key fields:
- `flow` — array of modules in execution order
- `metadata.instant` — true for webhook-triggered scenarios (real-time)
- `metadata.scenario.maxErrors` — how many consecutive errors before auto-deactivation
- `metadata.scenario.sequential` — true to process bundles one at a time (prevents race conditions)

## Module Template

Each module in the flow array:

```json
{
  "id": 1,
  "module": "google-sheets:addRow",
  "version": 2,
  "parameters": {
    "__IMTCONN__": 12345
  },
  "mapper": {
    "spreadsheetId": "abc123",
    "sheetId": "Sheet1",
    "values": {
      "0": "{{1.name}}",
      "1": "{{1.email}}"
    }
  },
  "metadata": {
    "designer": { "x": 300, "y": 0 },
    "restore": {},
    "expect": []
  }
}
```

Important:
- `id` — unique integer, referenced by other modules
- `module` — format is `appName:moduleName`
- `parameters.__IMTCONN__` — connection ID (get from `connections_list`)
- `mapper` — dynamic values, supports Make expressions like `{{1.fieldName}}`
- IDs in double curly braces reference output from module with that ID

## Error Handler Patterns

Error handlers are attached to modules via the `routes` property. Each handler type serves a different purpose.

### Resume (skip and continue)
Use when the step is optional:
```json
{
  "id": 2,
  "module": "builtin:Resume",
  "version": 1,
  "parameters": {},
  "mapper": {},
  "metadata": {
    "designer": { "x": 600, "y": 150 }
  }
}
```

### Break (pause for retry)
Use for rate limits or temporary failures:
```json
{
  "id": 3,
  "module": "builtin:Break",
  "version": 1,
  "parameters": {
    "retries": 3,
    "interval": 60
  },
  "mapper": {},
  "metadata": {
    "designer": { "x": 600, "y": 150 }
  }
}
```

### Ignore (swallow error silently)
Use rarely — only when you truly don't care:
```json
{
  "id": 4,
  "module": "builtin:Ignore",
  "version": 1,
  "parameters": {},
  "mapper": {},
  "metadata": {
    "designer": { "x": 600, "y": 150 }
  }
}
```

### Error notification pattern
For critical modules, add a notification after the error handler:
```json
{
  "id": 5,
  "module": "builtin:Resume",
  "version": 1,
  "parameters": {},
  "mapper": {},
  "metadata": {
    "designer": { "x": 600, "y": 150 }
  },
  "routes": [
    {
      "flow": [
        {
          "id": 6,
          "module": "email:ActionSendEmail",
          "version": 3,
          "parameters": { "__IMTCONN__": 99999 },
          "mapper": {
            "to": "user@example.com",
            "subject": "שגיאה בסנריו: {{scenarioName}}",
            "content": "שגיאה במודול: {{errorModule}}\nהודעת שגיאה: {{errorMessage}}\nנתונים: {{errorData}}"
          }
        }
      ]
    }
  ]
}
```

## Filter Patterns

Filters sit between modules and control data flow:

```json
{
  "id": 2,
  "module": "google-sheets:addRow",
  "version": 2,
  "filter": {
    "name": "רק לידים עם מייל תקין",
    "conditions": [
      [
        {
          "a": "{{1.email}}",
          "b": ".*@.*\\..*",
          "o": "pattern"
        }
      ]
    ]
  },
  "parameters": {},
  "mapper": {}
}
```

### Filter operators
| Operator | Meaning | Example |
|---|---|---|
| `equal` | equals | status = "active" |
| `not:equal` | not equals | status != "spam" |
| `exist` | field exists and not empty | email exists |
| `not:exist` | field is empty or missing | phone is empty |
| `pattern` | regex match | email matches pattern |
| `greater` | greater than | amount > 100 |
| `less` | less than | age < 18 |
| `contain` | contains text | name contains "Ltd" |
| `not:contain` | doesn't contain | email not contains "test" |

### Multiple conditions
- Conditions in the same inner array = AND
- Multiple inner arrays = OR

```json
"conditions": [
  [
    { "a": "{{1.status}}", "b": "active", "o": "equal" },
    { "a": "{{1.email}}", "o": "exist" }
  ],
  [
    { "a": "{{1.vip}}", "b": "true", "o": "equal" }
  ]
]
```
This means: (status=active AND email exists) OR (vip=true)

## Router Pattern

Routers split the flow into multiple branches:

```json
{
  "id": 3,
  "module": "builtin:BasicRouter",
  "version": 1,
  "parameters": {},
  "mapper": {},
  "metadata": {
    "designer": { "x": 450, "y": 0 }
  },
  "routes": [
    {
      "flow": [
        {
          "id": 4,
          "module": "google-sheets:addRow",
          "filter": {
            "name": "לידים חמים",
            "conditions": [[{ "a": "{{1.score}}", "b": "80", "o": "greater" }]]
          }
        }
      ]
    },
    {
      "flow": [
        {
          "id": 5,
          "module": "email:ActionSendEmail",
          "filter": {
            "name": "לידים קרים",
            "conditions": [[{ "a": "{{1.score}}", "b": "30", "o": "less" }]]
          }
        }
      ]
    },
    {
      "flow": [
        {
          "id": 6,
          "module": "builtin:BasicFeeder",
          "metadata": { "note": "ברירת מחדל — כל השאר" }
        }
      ]
    }
  ]
}
```

The last route without a filter acts as the fallback/"else" branch.

## Common Scenario Templates

### Template: Webhook → Process → Store → Notify

The most common pattern. Receives data, processes it, saves it, and notifies someone.

Modules:
1. **Custom Webhook** (trigger) — receives incoming data
2. **Set Variable / Transform** (optional) — clean and format data
3. **Google Sheets / Airtable / DB** — store the data
4. **Email / Slack** — send notification

### Template: Scheduled Sync

Periodically syncs data between two systems.

Modules:
1. **Schedule trigger** — runs every X minutes/hours
2. **Search/List** from source — get records since last run
3. **Iterator** (if multiple records) — process one by one
4. **Search** in destination — check if record exists
5. **Router** — create new or update existing
6. **Create/Update** in destination

### Template: Form → CRM → Email Sequence

Lead capture flow.

Modules:
1. **Webhook/Form trigger** — new form submission
2. **Filter** — validate required fields
3. **CRM Create Contact** — add to CRM
4. **Router**:
   - Branch A: VIP → Slack notification to sales team
   - Branch B: Regular → Add to email sequence
5. **Google Sheets** — log all leads for reporting

## Function Usage in Mapper

### Clean and format text
```
{{trim(lower(1.email))}}
```

### Fallback for empty fields
```
{{ifempty(1.phone; "לא צוין")}}
```

### Conditional value
```
{{if(1.amount > 1000; "VIP"; "רגיל")}}
```

### Format date for Israel
```
{{formatDate(1.created_at; "DD/MM/YYYY"; "Asia/Jerusalem")}}
```

### Build full name from parts
```
{{trim(ifempty(1.firstName; "") + " " + ifempty(1.lastName; ""))}}
```

### Extract domain from email
```
{{last(split(1.email; "@"))}}
```
