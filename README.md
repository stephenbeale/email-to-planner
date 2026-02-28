# Email to Planner

A Power Automate flow that adds Outlook emails as tasks in Microsoft Planner with one click.

## Prerequisites

- Microsoft 365 account with access to Power Automate, Outlook, and Planner
- An existing Planner plan with at least one bucket

## Setup

### 1. Create the flow

1. Go to [flow.microsoft.com](https://flow.microsoft.com)
2. Click **Create** > **Instant cloud flow**
3. Name it `Email to Planner`
4. Select the trigger **For a selected message (V2)** (Outlook connector)
5. Click **Create**

### 2. Configure the trigger

The trigger is added automatically. Leave the default settings.

### 3. Add the "Create a task" action

1. Click **+ New step**
2. Search for **Planner** and select **Create a task**
3. Fill in the required fields:

| Field | Value |
|-------|-------|
| **Group Id** | Select your Microsoft 365 Group or Team |
| **Plan Id** | Select your Planner plan |
| **Bucket Id** | Select the target bucket (e.g. "To Do") |
| **Title** | Select **Subject** from Dynamic content |

4. Click **Show advanced options** and set:

| Field | Value |
|-------|-------|
| **Start Date Time** | Select **Date Time Received** from Dynamic content |
| **Description** | Select **Body Preview** from Dynamic content |

5. Click **Save**

## Usage

### Outlook on the web / New Outlook desktop

1. Select an email
2. Click the **...** menu (or right-click the email)
3. Go to **Automate** > **Email to Planner**

### Classic Outlook desktop

1. Select an email
2. Go to **Home** ribbon > **Automate** > **Email to Planner**

### Outlook mobile

1. Open the email
2. Tap **...** > **Automate** > **Email to Planner**

## Optional Enhancements

These extra steps can be added after the "Create a task" action:

### Attach the email as a reference link

Add an **Update task details** (Planner) action. In the References section, add the email's **Web Link** from Dynamic content.

### Set a due date

Add a due date relative to today using an expression in the **Due Date Time** field:

```
addDays(utcNow(), 7)
```

This sets the due date to 7 days from now. Change the number to suit your workflow.

### Send a confirmation notification

Add a **Post message in a chat or channel** (Teams) action to confirm the task was created. Use Dynamic content to include the email subject in the message.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Automate" menu not visible | Ensure your Microsoft 365 plan includes Power Automate. The menu may take a few minutes to appear after creating a new flow. |
| Flow runs but no task appears | Check the flow run history at [flow.microsoft.com](https://flow.microsoft.com) for errors. Verify you selected the correct Group, Plan, and Bucket. |
| "Forbidden" or permissions error | You need to be a member of the Microsoft 365 Group that owns the Planner plan. |
| Body is truncated | **Body Preview** is limited to 255 characters. To capture the full email body, use **Body** instead (note: this includes HTML markup). |

## Licence

MIT
