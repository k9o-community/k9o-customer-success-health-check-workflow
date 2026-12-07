# Customer Success Health Check Workflow

A workflow template that runs weekly and records one health-check run for an account and period.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

The package holds workflow templates only. It declares no function and no route, so there is no code example: you activate a template.

1. Install the extension in your project.
2. Open the **Customer success account health check** draft.
3. Activate the workflow. It runs weekly.

## 2. What it does and does not do

**Customer success account health check** (`account_health_check`)

- Trigger: scheduled, weekly (`@weekly`). A missed run is skipped, not replayed.
- Step 1: inserts a row into the `cs_health_check_runs` collection with `accountId` and `period` from the trigger.

**Not included.** Signal pulls, the weighted score, Red, Yellow and Green classification, action routing and the chat alert are not part of the template. Add them on the workflow canvas.

## 3. Requirements

- A project with the extension installed.
- The project collection the templates write to: `cs_health_check_runs`.
- No credential, no external account and no permission.

## 4. Install and configure

Install the extension in your project. It declares no permission and has no setting. It declares no feature flag.

## 5. Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| A scheduled run that was missed does not happen | The template skips missed runs. | The next run follows the schedule. |
| A step you expect does not run | The step is not part of the template (section 2). | Add it on the workflow canvas. |

## 6. What it stores and where it sends data

The package declares no tables, functions or permissions of its own. The workflow, once you activate it, writes to the project collection named above. The templates call no vendor host.

## 7. Limits

The package declares no rate limit, payload cap or quota.

## 8. Placeholders

| Placeholder | Meaning |
|---|---|
| none | This page uses no placeholder. |
