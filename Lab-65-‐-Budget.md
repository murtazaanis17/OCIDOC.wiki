## What is an OCI Budget?

- An OCI Budget is a cost-monitoring and alerting tool in Oracle Cloud Infrastructure. You define a spending limit for a period, and OCI notifies you by email when actual or forecasted spend reaches the thresholds you set.

**Key point to stress:** Budgets do not stop or restrict resource usage. They only track and alert. Spending continues even after a threshold is crossed.

### Why use it?

* Prevent surprise bills
* Track spend per team, project, or environment
* Get an early warning through forecast alerts
* Support FinOps and cost-governance practices

**Core concepts**

<img width="711" height="346" alt="image" src="https://github.com/user-attachments/assets/2190224b-90e8-4afa-b660-1b4a162e56d3" />

**How it works (simple flow)**

Resources consume → Usage/cost data aggregated → Compared with budget
→ Threshold crossed → Email alert sent to recipients

Cost data is not real-time. Expect a delay of several hours, sometimes up to about 24 hours, before an alert fires.

## Practical Lab Steps

Step 1 - Open the Budgets page. Go to Menu >> Billing & Cost Management >> Budgets >> Create Budget

<img width="970" height="498" alt="image" src="https://github.com/user-attachments/assets/64bb3d9b-c0a1-4b29-9671-9c727c4318de" />

Step 2 - Configure the budget, Give name and description then select budget scope and schedule and budget amount

<img width="789" height="585" alt="image" src="https://github.com/user-attachments/assets/1418cf23-31f1-4d77-81fa-9c0a1e37a4a4" />

Step 3 - Create alert rules. We will go with Actual spend threshold metrix and threshold type is % of budget

<img width="889" height="494" alt="image" src="https://github.com/user-attachments/assets/ca1b5b1b-2e84-48ab-b2e5-75c839d0f1d9" />

Step 4 - Give the email address where the alert needs to be triggered with message.

<img width="865" height="467" alt="image" src="https://github.com/user-attachments/assets/84188e09-c4cc-4950-81b7-6b9df2a4bb11" />

Step 5 - Click Create to finish.

<img width="1212" height="457" alt="image" src="https://github.com/user-attachments/assets/120ec6e5-fc99-452d-b6e4-2588e18dc94e" />

<img width="958" height="605" alt="image" src="https://github.com/user-attachments/assets/b0a7eb98-4ad4-4aa4-8a6f-bbf19107303a" />

Step 6 - Create one more alert which will forecast spend

<img width="1173" height="617" alt="image" src="https://github.com/user-attachments/assets/2ada4136-5596-49b0-a687-c862742ad9e6" />

<img width="1210" height="570" alt="image" src="https://github.com/user-attachments/assets/198f6551-22e1-43e6-9d14-7a2662b2d5b8" />





