# 🏭 Smart Factory Fault Detection and Maintenance Agent

## 📌 Project Overview

The **Smart Factory Fault Detection and Maintenance Agent** is an AI-powered automation system developed using **n8n** to monitor machine conditions, identify potential faults, evaluate risk levels, and generate maintenance recommendations.

The system processes machine sensor data such as temperature and vibration to detect abnormal conditions. It uses AI-based maintenance planning, critic review, and human approval to support maintenance decisions.

## 🎯 Objectives

- Monitor real-time machine sensor data through webhooks.
- Validate machine IDs and sensor readings.
- Detect possible machine faults.
- Classify machine risk levels as LOW, MEDIUM, or HIGH.
- Generate AI-based maintenance plans.
- Review maintenance plans using a Critic Agent.
- Enable human manager approval.
- Track final maintenance approval or rejection status.

## 🛠️ Technologies Used

- n8n – Workflow Automation
- JavaScript – Data Validation and Fault Detection
- OpenAI Chat Model – AI Maintenance Planning
- Webhooks – Machine Sensor Data Integration
- AI Agents – Maintenance Planning and Review

## ⚙️ Workflow Architecture

1. **Webhook:** Receives machine sensor data.
2. **Code in JavaScript:** Validates machine ID, temperature, and vibration.
3. **If Node:** Checks whether the sensor data is valid.
4. **ReAct Agent – Fault Analysis:** Identifies possible machine faults and evaluates risk.
5. **AI Maintenance Planner:** Generates maintenance recommendations.
6. **Attach AI Plan:** Combines machine analysis with the AI-generated plan.
7. **Critic – Maintenance Plan Review:** Reviews the maintenance plan.
8. **Check Critic Approval:** Checks whether the plan passes the review.
9. **Human Approval – Manager:** Collects the manager's decision.
10. **Manager Decision Handling:** Processes the approval or rejection.
11. **Maintenance Approved / Maintenance Rejected:** Produces the final maintenance status.

## 📊 Risk Classification

| Condition | Risk Level | Recommendation |
|---|---|---|
| Temperature ≥ 90 and vibration ≥ 7 | HIGH | Stop and inspect after manager approval |
| Temperature ≥ 80 or vibration ≥ 6 | MEDIUM | Schedule maintenance inspection |
| Normal sensor readings | LOW | Continue monitoring |

## 🔄 Maintenance Approval Process

- The Critic Agent checks the maintenance plan.
- If the plan is approved, it proceeds to manager approval.
- The manager can approve or reject the maintenance plan.
- Approved plans receive the status `APPROVED`.
- Rejected plans receive the status `REJECTED`.

The critic also checks whether required spare parts are available for high-risk maintenance.

## 📥 Sample Input

```json
{
  "machine_id": "M001",
  "temperature": 95,
  "vibration": 8.5,
  "machine_status": "Running",
  "critical_machine": true,
  "spare_part_available": true
}
```

## 📤 Expected Analysis

- Machine ID: M001
- Temperature: 95
- Vibration: 8.5
- Possible Fault: Possible bearing damage or cooling system failure
- Risk Level: HIGH
- Maintenance Action: Stop and inspect the machine after manager approval.
- Final Status: Depends on manager approval.

## 🚀 How to Run

1. Import the workflow JSON file into n8n.
2. Configure the OpenAI Chat Model credentials.
3. Connect the required nodes.
4. Set up the webhook.
5. Send machine sensor data using an HTTP POST request.
6. Execute the workflow.
7. Review the fault analysis and AI maintenance plan.
8. Submit the manager's approval or rejection.
9. Check the final maintenance status.

## 💡 Key Features

- Automated machine fault detection.
- Sensor data validation.
- AI-powered maintenance planning.
- Risk-based decision support.
- Critic-based plan verification.
- Human-in-the-loop approval.
- Automated maintenance status tracking.

## 🔮 Future Enhancements

- Real-time IoT sensor integration.
- Predictive maintenance using Machine Learning.
- Machine performance dashboards.
- Email and SMS maintenance alerts.
- Historical fault analysis.
- Automated spare-part inventory monitoring.

## 👩‍💻 Author

Developed as an AI-based Smart Factory Automation Project.

## 📄 License

This project is available for educational and learning purposes.
