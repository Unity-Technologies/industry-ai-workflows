# Custom App Authoring

A **custom app** connects Pipeline Automation to your own code or an external
service. An app is versioned, and each version holds:

- **actions**: things a pipeline step can run (a Docker container or an HTTP request)
- **events**: webhooks that can trigger a pipeline through an automation

Apps are visible only to the organization that owns them. The owner is solely
responsible for the app's code, images and dependencies, and for complying with
any third-party service's terms. Source: Unity docs, *Create an app*
(`docs.unity.com/en-us/cloud/automation/automations-pipeline/create-app`), and
the Automation OpenAPI spec v0.0.98.

## Before you build an app: ask first

A custom app is a step beyond a pipeline. It is org-wide, it **can't be
deleted** (only its Draft versions can), and the org owns its code, images and
dependencies from then on. Most needs are met by an existing app, so:

1. **Check for a standard app first.** Run `list_apps` and look at the actions
   of the apps already there. Asset Transformer's *Execute custom script*
   covers most CAD and 3D scripting, and the Asset Manager actions cover
   uploads, metadata and references. If one fits, suggest it and build a
   pipeline instead (see `SKILL.md`).
2. **Ask the user explicitly** before creating an app: confirm that a custom
   app is really needed, and that they are allowed to create apps in their
   organization (some orgs keep this to a platform team).
3. Only then call `create_app` with `confirm=True`. Without it, the tool
   returns what it would create plus this reminder, and creates nothing.

Adding versions, actions or events to an app that already exists needs no
extra confirmation.

## Prerequisites

- The signed-in identity needs the **Automation Developer** role in the org.
- Every route is owner-org only: call the tools with the org that owns the app.

## Workflow

| Step | Tool | Notes |
|---|---|---|
| 1. Create the app | `create_app` (`confirm=True`) | Only after the checks above. Also creates the first version: **Draft**, **Private**, no actions or events |
| 2. Add actions | `create_app_action` | Body is `{action, definition}`; returns the `actionId` |
| 3. Add events (optional) | `create_app_event` | Flat body; webhook only |
| 4. Review | `get_app_version_config` | Shows the hidden `definition`s; `get_app_version` shows the user view |
| 5. Release | `change_app_version_status` → `Available` | The version becomes immutable |
| 6. Use it | pipeline step `action.actionId` | The org's own pipelines can use an Available version. Publishing isn't needed |
| Change later | `create_app_version` | Copies actions, events and secrets from `base_version` (default: latest) into a new Draft |

Other tools: `update_app` (name, description, URL, tags, logo, metadata),
`update_app_version` (metadata, `requiredEntitlements`; Draft only),
`delete_app_version` (unused Draft only), `update_app_action`,
`delete_app_action`, `get_app_event`, `update_app_event`, `delete_app_event`,
and `publish_app_version`.

`publish_app_version` makes a version **Public**, which is visible outside the
org. It needs `confirm=True` and the org feature flag
`automation_organization_creator_access`, and returns 403 without the flag. Ask
the user before calling it.

### Lifecycle

| From | Allowed targets |
|---|---|
| Draft | Available, Archived |
| Available | Deprecated (optional `archiving_date`, default 6 months) |
| Deprecated | Deprecated (new date), Archived |
| Archived | **none** (final) |

The service rejects any other transition. Draft versions can be changed.
Available versions are immutable. Users of a Deprecated version are notified.
Pipelines that use an Archived version can no longer run.

`Draft` is never a valid target: a version is born Draft and can't return to
it. Since only Draft versions can be deleted, **archiving is permanent**. The
version can't be revived, re-drafted or deleted. To fix or replace a version,
create a new one with `create_app_version`; to throw away a Draft, delete it.
(Verified live on prod, 2026-12-21: Archived → Draft, Available and Deprecated
all return 403, code 53.)

### Field rules

- App `name`: 2-64 chars. `description`: 20-256 chars.
- `version`: `MAJOR.MINOR.PATCH`, optionally `-rc.N`, `-fix.N` or
  `-sha.<7-14 hex>` (`0.1.0`, `0.1.0-rc.1`, `0.1.0-sha.1a2b3c4`).
- `logo`: base64 of a 128x128 PNG, JPG, GIF, TIFF or WEBP image.
- `app_id`: optional UUID. The service returns 409 if it's already in use and
  400 if it's malformed.
- Action and event `name`: 2-64 chars, letters, digits, spaces and hyphens only
  (`^[a-zA-Z0-9\- ]+$`). `description`: 20-256 chars.
- Parameter and secret `name`: `^[a-zA-Z][a-zA-Z0-9-_]*$`, 2-64 chars.
  `displayName`: 2-64 chars. `description`: **20-256 chars**, which is the most
  common cause of a 400.

## Actions

`create_app_action(app_id, app_version, action, definition)` sends
`{"action": {...}, "definition": {...}}`. `update_app_action` takes the **same
full body**, not a partial patch. Read the current body with
`get_app_version_config`, edit it, and send it back.

### `action` (visible to pipeline authors)

| Field | Notes |
|---|---|
| `name`, `description` | Required |
| `inputParameters` | Same schema as pipeline input parameters (`name`, `displayName`, `description`, `type`, `required`, plus optional `defaultValue`, `acceptedValues`, `regexPattern`, `isList`, `minItems`, `maxItems`, `masked`, `metadata`). Types: `Bool` `String` `Int` `Float` `Url` `UUID` `File` `Script` `Text` |
| `outputParameters` | `{name, displayName, description, type}` |
| `secrets` | `{secretName, displayName, description, required}`; users supply a Secret Manager key or a pipeline secret |
| `requirements` | `{"configurationIds": [...]}` picks the compute profile. `21a311c6-da72-488a-9688-374824e1c751` is the docs' lowest profile. `entitlements: [{entitlementIds, description}]` |
| `timeout` | Optional. If you set it, include all three: `{defaultValue, minValue, maxValue}` in seconds, with max ≤ 86400. System defaults are 300 / 300 / 86400. The docs say both "min at least 60" and "minimum 300", so use 300 or more to be safe |
| `terminationGracePeriodSeconds` | Seconds between SIGTERM and kill |
| `storages` | `{name, description, required, recommended}`: pipeline storages the action can mount |

### `definition` (hidden; how the action runs)

**HTTP request**

```json
{
  "type": "httprequest",
  "url": "https://api.open-meteo.com/v1/forecast?latitude={{inputParameters.latitude}}&longitude={{inputParameters.longitude}}&current=temperature_2m",
  "method": "GET",
  "headers": {},
  "payload": "",
  "expectedReturnCode": "200",
  "outputMapping": {
    "actionOutputs": [
      {"type": "expression", "name": "temperature",
       "expression": "fromJSON(actionOutputs.result).current.temperature_2m"}
    ]
  }
}
```

`expectedReturnCode` is a string. The response body is available as
`actionOutputs.result`, and an output parameter named `result` maps to it
automatically.

**Docker**

```json
{
  "type": "docker",
  "imageName": "python:3.12-slim",
  "command": ["/bin/sh", "-c"],
  "args": ["python /workspace/app-data/myApp/{{system.stepId}}/run.py"],
  "environmentMapping": [
    {"name": "MESSAGE", "value": "{{inputParameters.message}}"},
    {"name": "API_KEY", "value": "{{secrets.apiKey}}"}
  ],
  "artifacts": [
    {"name": "script", "path": "/workspace/app-data/myApp/{{system.stepId}}/run.py",
     "data": "import os\nprint(os.environ['MESSAGE'])\n"}
  ],
  "errorCodes": [{"exitCode": 1, "message": "Custom error message"}],
  "internalStorages": [{"type": "disk", "name": "scratch", "sizeLimit": "512Mi"}],
  "outputMapping": {
    "actionOutputs": [
      {"type": "file", "name": "report", "file": "/workspace/app-data/myApp/{{system.stepId}}/report.txt"}
    ]
  }
}
```

- **Images must be public and come from a registry that doesn't need
  authentication.** A name with no registry host means Docker Hub. Unity
  doesn't host images, and anyone can pull a public image, so keep secrets and
  proprietary code out of it. Pin tags.
- `command` replaces the image entrypoint.
- `/workspace/` is Unity-provided storage that all steps share. Namespace your
  files under `{{system.stepId}}`.
- `{{inputParameters.x}}` is substituted as a plain string with **no
  escaping**. Pass values that can contain spaces or shell characters, and all
  secrets, through `environmentMapping`, not `command` or `args`.
- `artifacts` are input files written before the container starts. `data` is
  limited to 2 MB and can contain placeholders.
- `errorCodes`: `exitCode` 1-255. Unmapped codes report the Kubernetes reason.
- `internalStorages`: `type` is `disk` or `memory`, and memory storage counts
  against the pod's RAM. `sizeLimit` takes `Ki`, `Mi` or `Gi`. The name is
  lowercase and DNS-style. Reference it as `{{internalStorages.<name>}}` in
  `command` and `args`. It's deleted when the action ends.
- `outputMapping.actionOutputs`: each entry has `type` `expression` (an
  expr-lang `expression`) or `file` (a `file` path that must exist when the
  action ends). `name` must match an `outputParameters` name exactly.

## Events

`create_app_event(app_id, app_version, event)` sends a **flat** body with no
wrapper. `inputParameters` and `outputParameters` are both required; pass `[]`
for none. Only webhook events are supported. Users see the name, description,
parameters and secrets. The `definition` is hidden.

```json
{
  "name": "Pull Request Closed",
  "description": "Triggers when a pull request is closed in the given GitHub repository.",
  "inputParameters": [
    {"name": "repository", "displayName": "Repository", "type": "String", "required": true,
     "description": "The GitHub repository in owner/repo format."}
  ],
  "outputParameters": [
    {"name": "pullRequestTitle", "displayName": "PR title", "type": "String",
     "description": "The title of the pull request that was closed."}
  ],
  "secrets": [
    {"secretName": "githubToken", "displayName": "GitHub Token", "required": true,
     "description": "The GitHub token for authentication."}
  ],
  "definition": {
    "type": "webhook",
    "url": "https://api.github.com/repos/{{inputParameters.repository}}/hooks",
    "headers": {"Accept": "application/vnd.github.v3+json",
                "Authorization": "token {{secrets.githubToken}}"},
    "body": {"name": "web", "active": true, "events": ["pull_request"],
             "config": {"url": "{{webhook.url}}", "content_type": "json",
                        "insecure_ssl": "0", "secret": "{{webhook.secretToken}}"}},
    "deleteUrl": "https://api.github.com/repos/{{inputParameters.repository}}/hooks/{{webhook.response.id}}",
    "deleteBody": {},
    "eventFilter": {"action": "closed"},
    "signature": {"algo": "HMACSHA256", "verifyHeader": "X-Hub-Signature-256"},
    "outputParameterMapping": {"pullRequestTitle": "{{payload.pull_request.title}}"}
  }
}
```

- `url`, `headers` and `body` define the **subscribe** call to the external
  service. `deleteUrl` and `deleteBody` define the unsubscribe call.
- Placeholders: `{{inputParameters.x}}`, `{{secrets.x}}`, `{{webhook.url}}`
  (the callback URL), `{{webhook.secretToken}}` (a 32-character signing key, or
  the automation's `eventSecretToken` if it sets one), `{{webhook.response.id}}`
  (the id the service returned on subscribe), and `{{payload.<path>}}`.
- `eventFilter`: top-level payload keys mapped to values, compared as strings.
  Separate alternatives with `|`, and use `*` to match any value. Nested keys
  need `"useExtendedFilters": true`, which also allows `a.b.c` keys and
  `{{inputs.parameters.name}}` inside values.
- `signature.algo` supports only `HMACSHA256`.
- Unmapped output parameters keep their default value.

## Gotchas

- Actions and events can only change while the version is **Draft**. After
  `Available`, make a new version with `create_app_version`.
- An action's `actionId` embeds the app version. Pipelines pin it, so a new app
  version means updating the pipeline's `actionId`s.
- Ids are derived, not random: `<appId>-<version>-<Name with spaces as
  hyphens>` for both actions and events (e.g.
  `…-0.0.1-Get-Temperature`). `create_app_action` returns it as
  `action.actionId`; `create_app_event` returns it as top-level `id`.
  (Verified live on prod, 2026-12-21.)
- `create_app_version` with `base_version` copies the base version's actions
  into the new Draft, under new version-scoped ids.
- **There is no app delete.** The API only deletes Draft versions; any other
  status returns 403 with code 53. Deleting an app's last non-archived version
  removes the app from `list_apps`, but archived versions stay and remain
  readable through `get_app_version_config`. To clean up a test app, delete its
  Draft versions and **don't archive anything first**. (Verified live on prod,
  2026-12-21.)
- To edit an action, read it from `get_app_version_config`, drop
  `action.actionId`, change what you need, and send `action` + `definition`
  back through `update_app_action`.
- A pipeline that references a Draft app version can never become Available
  (error 53). Make the app version Available first.
- `get_app_version` hides definitions. Use `get_app_version_config` (owner org)
  to see them.
