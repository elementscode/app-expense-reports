![Expense Reports: The reports waiting for a decision, oldest first, and the reports an approver decided recently.](.github/expense-reports.png)

# Expense Reports

An open source expense report tool for a company's employees and approvers, with receipt photos, reports that move from draft to approved or sent back, emails at each step and monthly totals. Use the expense report tool as it is, or ask an AI agent such as Claude Code for each change your company needs.

**[Run the expense report tool on your machine](https://elements.dev/apps/expense-reports)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Expenses with receipts.** An employee adds an expense with a date, an amount, a merchant, a category, a note and a photo of the receipt.
- **Reports.** An employee groups expenses into a report, adds or removes expenses while the report is a draft, and submits the report for approval.
- **Approval queue.** An approver sees the submitted reports with the oldest first, opens a report and its receipts, and approves the report or sends the report back with a comment.
- **Sent back reports.** The approver's comment appears on the report in the employee's list. The employee fixes the report and submits the report again.
- **Email notifications.** Every other approver gets an email when an employee submits a report. The employee gets an email when an approver approves the report or sends the report back.
- **Monthly totals.** An approver picks a month and sees the approved and pending amounts by category and by person.

## Elements

You continue building the expense report tool with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This expense report tool is built with these parts of Elements:

- **Sign-in and sessions.** Employee and approver accounts, and the pages only an approver can open.
- **Channels.** A new, approved or sent back report appears on the approver's queue and on the employee's list when the status changes.
- **File uploads.** The receipt photo attached to each expense, which the app checks for type and size.
- **Jobs.** A background job sends each submitted report email and each decision email.
- **Email.** The email to approvers when a report is submitted and the email to the employee when a report is decided.
- **RPC functions.** The browser calls server functions directly to add an expense, submit a report and approve or send back a report.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
