# Website Customer Inquiry Automation

## Project Overview

The Website Customer Inquiry Automation is a workflow built with **Zapier, Tally, and Google Sheets** to automate the handling of customer inquiries submitted through a website form.

The workflow was designed around a business scenario where a company receives customer inquiries and needs to record the submissions, notify its sales team, and send different email responses based on the customer's selected budget.

The automation reduces the need to manually process each inquiry and helps ensure that customer submissions are properly recorded and followed up.

## Workflow Snapshot (ZAP)

<img width="873" height="512" alt="Screenshot 2026-12-08 014856" src="https://github.com/user-attachments/assets/086edb32-60d5-4791-91e9-d5fa458c3f6d" />


## Business Problem

When customers submit inquiries through a website, businesses may need to manually:

- Review the submitted customer information.
- Record each inquiry in a spreadsheet.
- Notify the sales team about new submissions.
- Review the customer's budget.
- Send an appropriate response to the customer.

Handling these steps manually can become repetitive and time-consuming.

## Project Objective

To build an automated workflow that:

- Collects customer inquiries through a Tally form.
- Formats the submitted customer information.
- Records each inquiry in Google Sheets.
- Notifies the sales team when a new inquiry is received.
- Routes inquiries based on the customer's selected budget.
- Sends an appropriate email response to the customer.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Tally | Collects customer inquiries through a form. |
| Zapier | Connects the applications and automates the workflow. |
| Google Sheets | Stores submitted customer inquiry records. |
| Gmail | Sends notifications and customer email responses. |

## Form Fields

The Tally form collects the following information:

| Field | Description |
|---|---|
| Full Name | Customer's full name. |
| Email Address | Customer's email address. |
| Phone Number | Customer's contact number. |
| Company Name | Name of the customer's company. |
| Type of Inquiry | Sales, Support, or Partnership. |
| Budget | Below $500, $500–$1,000, or Above $1,000. |
| Message | Details of the customer's inquiry. |

## Workflow Implementation

The automation follows this sequence:

1. **Tally Form Submission:** The workflow starts when a customer submits the inquiry form.

2. **Data Formatting:** The submitted customer information is formatted before being passed to the next step.

3. **Google Sheets:** The customer's inquiry details are added as a new row in Google Sheets for record-keeping.

4. **Sales Team Notification:** An email notification is sent to the sales team to inform them about the new inquiry.

5. **Budget-Based Routing:** Zapier Paths evaluates the customer's selected budget and directs the inquiry to the appropriate path.

6. **Delay:** A delay is introduced before the customer response email is sent.

7. **Customer Email Response:** The customer receives an email based on the budget category matched by the workflow.

## Budget-Based Routing Logic

The workflow uses three paths to handle the available budget categories.

| Path | Budget Condition | Action |
|---|---|---|
| Path A | Below $500 | Sends an email explaining that the company's current services may not be suitable for the customer's budget. |
| Path B | Above $1,000 | Sends a standard confirmation email acknowledging the inquiry. |
| Path C | $500–$1,000 | Configured as the fallback path and sends its dedicated customer email response. |

### Understanding the Fallback Path

The fallback path handles inquiries that do not match the conditions specified in the preceding paths.

In this workflow, after the Below $500 and Above $1,000 conditions are evaluated, the fallback path handles the remaining budget category: $500–$1,000.

This ensures that each of the three budget categories has a corresponding customer response.

## Workflow Summary

The complete workflow can be represented as:

```text
Tally Form Submission
         |
         v
  Format Customer Data
         |
         v
 Add Row to Google Sheets
         |
         v
Notify Sales Team
         |
         v
    Zapier Paths
         |
    +----+----+
    |    |    |
    v    v    v
  Path A Path B Path C
    |    |    |
    v    v    v
  Delay Delay Delay
    |    |    |
    v    v    v
Customer Email Responses
```

## Key Learning Outcomes

Working on this project provided practical experience in:

- Building multi-step workflows with Zapier.
- Connecting Tally forms to Google Sheets.
- Mapping and formatting form submission data.
- Configuring automated email notifications.
- Implementing conditional routing with Zapier Paths.
- Understanding and applying fallback paths.
- Troubleshooting application connections and path conditions.
- Testing workflow logic to ensure that inquiries follow the appropriate route.

One important lesson from this project is that building an automation is not just about connecting applications. It is also about understanding the business process and ensuring that the workflow addresses the actual requirements.

## Conclusion

The Website Customer Inquiry Automation demonstrates how no-code automation tools can be used to connect form submissions, data storage, team notifications, and customer email responses in one workflow.

The project was built around a defined business scenario, with the workflow logic structured to meet the identified automation requirements.

**Tools:** Zapier | Tally | Google Sheets | Gmail
