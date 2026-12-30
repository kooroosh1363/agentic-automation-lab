# Smart Project Management with AI

**Exercise 17 · Intermediate · n8n** | [Import file](workflow.json) · [Test a request](#test-a-request) · [Verify assignment](#verify-assignment) · [Weekday report](#weekday-report)

Turn a free-text request into a task in Google Sheets and announce the assignment in Slack. OpenAI extracts the task details. JavaScript selects the assignee using the team’s skills and recorded hours. A separate scheduled branch drafts a project update by email.

> **Two details matter for repeat runs.** If nobody matches a requested skill, everyone becomes eligible. The workflow calculates the assignee’s new workload in memory but leaves the team sheet unchanged.

![n8n canvas showing the task intake and scheduled email branches](screenshots/workflow-diagram.png)

## Set up the lab

Import [workflow.json](workflow.json) into n8n. Keep the workflow inactive during manual tests and use a test spreadsheet, a private Slack channel and a test mailbox.

| Nodes | Configuration |
| --- | --- |
| **AI Task Parser** and **AI Risk & Progress Analysis** | Connect OpenAI credentials. The export selects `gpt-4`. Both downstream consumers expect a JSON string in `message.content`. |
| **Fetch Team Workload**, **Save Task to DB** and **Fetch All Tasks** | Connect Google Sheets and replace `YOUR_GOOGLE_SHEET_ID` in all three nodes with the same spreadsheet ID. |
| **Notify Team on Slack** | Connect a bot with access to the test channel and replace `#project-updates`. |
| **Send Daily Report Email** | Connect SMTP and replace the example sender and recipient addresses. |

Create two tabs. Paste each tab-separated block into cell A1 of the matching tab.

**TeamMembers** — use numeric cells for `current_hours` and comma-separated text for `skills`.

```text
name	email	slack_id	skills	current_hours
Mina	mina@example.com	U001	Python, SQL	8
Sam	sam@example.com	U002	Python, React	4
Alex	alex@example.com	U003	Design	2
```

**Tasks** — leave the rows below the headers empty for the first run.

```text
task_id	title	description	priority	estimated_hours	assigned_to	status	created_at	deadline
```

## Test a request

Start listening for a test event in **Task Request Webhook**. Paste its Test URL for `POST new-task-request` into the command below.

```bash
TEST_URL='REPLACE_WITH_N8N_TEST_URL'
curl -i -X POST "$TEST_URL" \
  -H 'Content-Type: application/json' \
  -d '{
    "request_text": "Fix the CSV export bug in Python. High priority. Estimate 3 hours.",
    "requester": "Taylor"
  }'
```

Inspect the webhook output before relying on the result. The export reads both fields at the top level. If your webhook puts them inside `body`, update these references in your imported copy.

| Location | Value for a nested payload |
| --- | --- |
| **AI Task Parser** → Raw Request | `{{ $json.body.request_text }}` |
| **AI Task Parser** → Requested By | `{{ $json.body.requester }}` |
| **Smart Assignment Logic** → created_by | `$('Task Request Webhook').first().json.body.requester` |

The webhook waits for the last node. If Slack fails, check **Tasks** before retrying. The append happens first, and a retry can create a second task.

## Verify assignment

The model may infer extra skills from the request. To test the assignment rules independently, pin this sample output on **AI Task Parser** and rerun the manual test with the sample team.

```json
{
  "message": {
    "content": "{\"title\":\"Fix CSV export\",\"description\":\"Repair CSV export in Python.\",\"priority\":\"high\",\"estimated_hours\":3,\"required_skills\":[\"Python\"],\"task_type\":\"bug\"}"
  }
}
```

**Expected result**

 Mina and Sam match Python. Sam has fewer recorded hours, so **Smart Assignment Logic** returns `assigned_to: Sam`, `previous_workload: 4` and `new_workload: 7`. Alex has fewer hours overall but lacks Python.

Check that **Tasks** contains a new `TASK-` ID, status `To Do` and a deadline three calendar days after creation. Compare the ID with the Slack message. Slack formats the date using `fa-IR`, while the sheet receives an ISO timestamp.

Change only `required_skills` in the pinned response to explore the other cases.

| Required skills | Expected assignee | Reason |
| --- | --- | --- |
| `["SQL"]` | Mina | Only Mina lists SQL. |
| `["SQL", "React"]` | Sam | Matching any one skill is enough. Sam has fewer hours than Mina. |
| `["Go"]` or `[]` | Alex | With no matches, the code compares the entire team. |

Skill matching ignores case and compares whole skill names. Equal workloads favor the later matching row. If hours arrive as strings, the comparison can put `"10"` before `"4"`. Check the **Fetch Team Workload** output for numeric values and at least one team member.

Deadlines use **1 calendar day** for `critical`, **3** for `high` and **7** for all other priorities. Unpin the parser after testing. To make future assignments reflect new work, update `TeamMembers.current_hours` manually or add a write-back step.

## Weekday report

**Daily Report Schedule** runs at 17:00 Monday through Friday (`0 17 * * 1-5`). Confirm the schedule timezone before activation.

The report is a demonstration. **Fetch All Tasks** reads the sheet without filtering by status, but the AI prompt uses only `$input.first().json`. The task schema also lacks a completion timestamp, so the email cannot reliably count tasks completed today.

For a project-wide report, record `completed_at` on completion, aggregate the rows into one item and calculate totals before asking the model for a summary. Test with one open task and one task completed today. Verify that a single email shows one active task and one completion.

## License and contributions

This workflow is provided as-is for educational and commercial use. Forks and improvements are welcome.

Created by **Koroosh** for [agentic-automation-lab](../) · 2026
