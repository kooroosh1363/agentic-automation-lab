# Smart LMS Education Automation

**Exercise 18 · Intermediate · n8n** | [Workflow JSON](workflow.json) · [Register a student](#register-a-student) · [Submit a quiz](#submit-a-quiz) · [Test the grading rules](#test-the-grading-rules)

This learning management system (LMS) exercise uses OpenAI to suggest a learning path, grade a quiz and draft a weekly report. Registration writes to Google Sheets. Quiz submissions run independently and carry their own student details.

> **Use a test mailbox.** Scores from 50 through 69 can trigger a congratulations email even though the grading prompt sets the pass mark at 70. The email mentions an attachment, but the workflow does not generate or attach a certificate.

![n8n workflow with separate registration, quiz and weekly reporting branches](screenshots/workflow-diagram.png)

## Set up the lab

1. Import [workflow.json](workflow.json) into n8n. Keep it inactive while testing with synthetic student data.
2. Connect OpenAI credentials to **AI Level Assessment**, **AI Quiz Grading** and **AI Weekly Analytics**. The export selects `gpt-4`. Downstream expressions parse a JSON string from `message.content`. Check this field if you change the model or node version.
3. Connect Google Sheets to **Save Student to DB** and **Fetch All Students**. Replace `YOUR_GOOGLE_SHEET_ID` in both nodes. Create a tab named `Students` and paste the tab-separated header below into A1.
4. Configure SMTP for all four email nodes. Replace `lms@yourcompany.com` and `admin@yourcompany.com`, and route all student emails to a test inbox.

```text
student_id	student_name	email	current_level	current_module_index	status	enrollment_date
```

### Check where n8n puts the request body

Both webhooks use POST and wait for the last node. For each example, start listening for a test event on the corresponding webhook and paste its Test URL into the command.

The export expects top-level fields. If the webhook output nests the payload under `body`, make these changes in your imported copy before repeating the test.

| Node | Adaptation for nested input |
| --- | --- |
| AI Level Assessment | Use `$json.body.student_name`, `$json.body.background` and `$json.body.quiz_answers` in the prompt expressions. |
| Create Learning Path | Set `const student = $('Student Registration Webhook').first().json.body;` |
| AI Quiz Grading | Use `$json.body.student_id`, `$json.body.module_name` and `$json.body.answers` in the prompt expressions. |
| Update Progress & Risk Check | Set `const quizData = $('Quiz Submission Webhook').first().json.body;` |

## Register a student

Use **Student Registration Webhook** (`student-registration`).

```bash
REG_URL='PASTE_REGISTRATION_TEST_URL'
curl -i -X POST "$REG_URL" \
  -H 'Content-Type: application/json' \
  -d '{
    "student_name": "Sam Lee",
    "email": "sam@example.com",
    "background": "New to Python, familiar with spreadsheets.",
    "quiz_answers": "What does len([1, 2]) return? My answer is 2."
  }'
```

Look for a new row with a `STU-` ID, module index `0` and status `active`. Copy the ID for the quiz. If email delivery fails, check the sheet before retrying because registration appends a row before sending mail.

**Missing first module?** The sheet mapping omits `recommended_modules`. If the welcome email cannot read it after the append, reference `{{ $('Create Learning Path').first().json.recommended_modules[0] }}` directly. Add your quiz URL to the template where it promises a link.

## Submit a quiz

Use **Quiz Submission Webhook** (`quiz-submission`). Replace the example ID with the one from the sheet. Include the name and email again because this branch does not look up the student.

```bash
QUIZ_URL='PASTE_QUIZ_TEST_URL'
curl -i -X POST "$QUIZ_URL" \
  -H 'Content-Type: application/json' \
  -d '{
    "student_id": "STU-1234567890000",
    "student_name": "Sam Lee",
    "email": "sam@example.com",
    "module_name": "Python Lists",
    "answers": "What is the first index of a Python list? My answer is 0."
  }'
```

Inspect **Update Progress & Risk Check** for the score, feedback, weak areas and status. These values exist in the execution only. The quiz branch leaves the `Students` row unchanged.

## Test the grading rules

Pin the following sample output on **AI Quiz Grading** during a manual test. Change the score and boolean inside the string for each row below. This isolates routing from variations in model output.

```json
{
  "message": {
    "content": "{\"score\":69,\"passed\":false,\"feedback\":\"Review list indexing.\",\"weak_areas\":[\"Indexing\"]}"
  }
}
```

| Score | Model returns `passed` | Computed status | `is_at_risk` | Email destination in the export |
| --- | --- | --- | --- | --- |
| 49 | false | `at_risk` | true | Send Remedial Help |
| 50 | false | `active` | false | Send Certificate |
| 69 | false | `active` | false | Send Certificate |
| 70 | true | `module_completed` | false | Send Certificate |

**Check Quiz Result** tests only `is_at_risk`. Its fallback output is named `passed`, so every score of 50 or more takes that path. Unpin the sample after testing.

Before using real submissions, validate the score against a grading rubric and route scores below 50 to support, 50–69 to a retry and 70–100 to module completion. Verify course completion separately before issuing a certificate.

## Weekly report

**Weekly Analytics Schedule** runs Mondays at 09:00 (`0 9 * * 1`) in the configured schedule timezone. **Fetch All Students** reads the sheet, but **AI Weekly Analytics** includes only `$input.first().json` in its prompt.

To report on the whole class, save quiz results by student ID with module and grading time, then aggregate the records before sending one summary to the model. Check the totals against a small test cohort before relying on the report.

## License and contributions

This workflow is provided as-is for educational and commercial use. Forks and improvements are welcome.

Created by **Koroosh** for [agentic-automation-lab](../) · 2026
