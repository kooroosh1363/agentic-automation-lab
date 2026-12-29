# Smart Building Management with IoT

**Exercise 16 · Intermediate · n8n** | [Workflow JSON](workflow.json) · [Test a reading](#test-a-reading) · [Check the routing](#check-the-routing) · [Daily report](#daily-report)

Send a room reading to n8n and follow it through an OpenAI assessment, a routing decision and a Google Sheets log. Depending on the assessment, the workflow can also send a Telegram alert or post HVAC and lighting recommendations to a building management system (BMS).

> **Use a mock BMS for this exercise.** The HTTP node forwards model-generated text directly. Keep physical controls and emergency systems independent of this demo.

![n8n workflow showing sensor processing and scheduled reporting](screenshots/workflow-diagram.png)

## Set up a test environment

Import [workflow.json](workflow.json) into n8n and keep the workflow inactive during manual tests. Use synthetic readings and store secrets in n8n credentials.

| Integration | Configuration |
| --- | --- |
| OpenAI | Connect both AI nodes. The export selects `gpt-4` and expects a JSON string in `message.content`. Inspect the output if you change models or node versions. |
| Google Sheets | Connect both Sheets nodes, replace `YOUR_GOOGLE_SHEET_ID` in each and create a tab called `SensorLogs`. Use the header row below. |
| Telegram | Connect a test bot and replace `YOUR_FACILITY_MANAGER_CHAT_ID` with a private test chat ID. |
| BMS | In **Adjust HVAC & Lighting**, replace the placeholder URL with a mock POST endpoint. Remove the sample Authorization header or configure a test credential. |
| Email | For the scheduled branch, connect SMTP and replace both sample addresses with test addresses. |

Paste this tab-separated row into cell A1 of `SensorLogs` and verify that each field occupies one column.

```text
timestamp	sensor_id	zone	temperature	humidity	co2	energy_kwh	motion	risk_level	anomaly_type	hvac_action
```

## Test a reading

In **IoT Sensor Webhook**, start listening for a test event. Copy the Test URL for `POST iot-sensor-data` into the command below.

```bash
TEST_URL='REPLACE_WITH_N8N_TEST_URL'
curl -i -X POST "$TEST_URL" \
  -H 'Content-Type: application/json' \
  -d '{
    "sensor_id": "SENS-042",
    "zone": "Meeting Room A",
    "temperature": 22.5,
    "humidity": 45,
    "co2": 650,
    "motion": true,
    "energy_kwh": 1.2
  }'
```

Use °C for temperature, percent for humidity, ppm for CO₂ and kWh for energy. Send one reading per request. The webhook waits for the last node to finish.

1. Inspect **Process Sensor Data**. Expect `building_zone` to be `Meeting Room A`, `sensor_id` to be `SENS-042` and `temperature` to be `22.5`.
2. If you see `Main Hall`, a random sensor ID or missing readings, check the webhook output. The exported code reads the top level. If the payload is under `body`, replace the first declaration in **Process Sensor Data** in your imported copy with the following lines.

   ```js
   const input = $input.first().json;
   const sensorData = input.body ?? input;
   ```

3. Send the reading again after any edits. Confirm the AI prompt contains the measurements and check the resulting row in `SensorLogs`. The `hvac_action` column records a recommendation even when no HTTP request was sent.

## Check the routing

For a repeatable manual test, pin this sample output on **AI Anomaly Analysis** after running the sensor nodes. Change the two routing fields inside the string for each test. Unpin the output when finished.

```json
{
  "message": {
    "content": "{\"requires_emergency_alert\":false,\"risk_level\":\"high\",\"anomaly_type\":\"High Temp\",\"hvac_recommendation\":\"Increase cooling\",\"lighting_recommendation\":\"Maintain current\",\"summary\":\"Test reading above target.\"}"
  }
}
```

| `requires_emergency_alert` | `risk_level` | Expected destination |
| --- | --- | --- |
| `true` | `critical` | Telegram test chat, then Sheets |
| `false` | `high` | Mock BMS, then Sheets |
| `false` | `low` or `medium` | Sheets directly |
| `false` | `critical` | Sheets directly via fallback |

**The alert rule checks the boolean flag.** A `critical` label alone falls through to the output named `normal`. If both rules match (`true` and `high`), check the Switch node’s match settings in your imported copy.

For the sample above, look for a POST containing `zone`, `hvac_action` and `lighting_action` at the mock endpoint. If the log row is missing, inspect the Telegram or HTTP execution first. A failure there can stop the branch before it reaches Sheets.

## Daily report

**Daily Report Schedule** uses `0 8 * * *` (08:00 in the configured schedule timezone). Check the timezone against the building’s local time. The separate after-hours calculation uses the JavaScript runtime clock and flags hours before 08:00 or from 19:00 onward.

The export has two limitations that affect the email totals.

- **Fetch Yesterday Logs** reads the sheet without a date filter.
- **AI Daily Report Generation** inserts only `$input.first().json` into the prompt. It does not aggregate all rows.

To produce a daily summary, filter timestamps from yesterday’s local midnight up to, but excluding, today’s midnight. Compute counts and averages in code, then pass one summary item to the AI node for narration.

**Verification exercise:** Add two readings from yesterday at 20 °C and 24 °C and one from today at 30 °C. After implementing the filter and aggregation, check that one test email reports two readings averaging 22 °C.

## License and contributions

This workflow is provided as-is for educational and commercial use. Forks and improvements are welcome.

Created by **Koroosh** for [agentic-automation-lab](../) · 2026
