# Error-Handled Alert & Retry Layer

This n8n workflow simulates a failing API call, retries it, and sends real-time alerts to Slack while recording error details in a Google Sheet — a reusable template for building reliable, self-healing automations.

---

## 🚀 How It Works
1. **Trigger:** Manual (used here for testing).
2. **Simulated API Call:** HTTP Request node calls a test endpoint (`https://httpstat.us/500`) to simulate a failure.
3. **Retry Handling:** Node is configured with `retryOnFail: true`, attempting up to 3 retries before marking as failed.
4. **Failure Check:** `If` node checks whether the request returned an error.
5. **Slack Alert:** Sends a detailed alert to `#automation-alerts` with:
   - Workflow name  
   - Node name  
   - Error message  
   - Timestamp (IST)
6. **Logging:** Logs each failure event in a Google Sheet (`n8n_automation_alerts`) with key metadata.
7. **Merge:** Combines data from Slack + API failure before writing to the log.

---

## 🧩 Tech Stack
n8n • Slack API • Google Sheets API • HTTP Request • Error Handling • JavaScript

---

## 📈 Example Flow
[Manual Trigger] ➜ [Simulated API Call (500 Error)] ➜ [If Check: Failed?] ➜ [Slack Alert] ➜ [Merge] ➜ [Append to Google Sheet]


---

## 🧠 Google Sheet Schema
| Column | Description |
|--------|--------------|
| workflow | Name of the workflow that failed |
| node | Node that triggered the error |
| error | Error message from the failed API call |
| timestamp | When the failure occurred |
| status | Hardcoded as `"failed"` |
| attempts | Retry attempts count |
| slack_ts | Slack message timestamp |
| slack_channel | Slack channel used for notification |

---

## ⚙️ Setup
1. Import `Retry Test with Simulated Failure.json` into n8n.
2. Connect credentials:
   - **Slack API:** Bot with `chat:write` permission  
   - **Google Sheets (OAuth2)** for log storage
3. Replace the Sheet ID and Slack channel name with your own.
4. (Optional) Replace the API URL with any real endpoint you want to test reliability on.
5. Run the workflow manually to test failure simulation.

---

## 💡 Use Cases
- Attach to any production workflow as a **sub-workflow** using “Execute Workflow On Error”.
- Automatically alert and log failures from other automations.
- Build resilience and visibility into your automation pipelines.

---

## 📸 Demo
<img width="1317" height="372" alt="image" src="https://github.com/user-attachments/assets/6486f1d8-a4d5-493e-b5ec-0d4ccd8ad205" />

---

## 📄 License
MIT © 2025 Aditya
