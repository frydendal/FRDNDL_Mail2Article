# Joomla Scheduler and cron

Mail2Article runs through Joomla Scheduled Tasks. The task type must be visible as **Fetch mail and create articles**.

Configure a Joomla Web Cron or server CLI cron runner according to the Joomla documentation and hosting environment. The runner must execute frequently enough to meet the task interval.

After setup:
- confirm the task is enabled;
- run it manually once;
- confirm Last Executed and Times Executed advance;
- inspect the task execution history and Mail2Article Recent activity;
- resolve overdue-task warnings by fixing the cron runner, not by suppressing the warning.

Do not run multiple overlapping copies of the same fetch task unless concurrency behaviour has been explicitly tested.
