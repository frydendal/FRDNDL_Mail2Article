# Troubleshooting

## Fetch mail and create articles task type is missing
Confirm the `plg_task_mail2article` plugin is installed and enabled. In a clean install, verify the full package installed both the component and task plugin. Review Joomla Extensions → Manage and the Scheduled Tasks task-type list.

## Overdue Scheduled Tasks warning
Check that Joomla Web Cron or CLI cron is configured and runs regularly. Verify Last Executed and Next Execution for enabled tasks.

## IMAP connection failure
Check hostname, port, TLS mode, username, password, mailbox folder and server IMAP availability. Run the connection test from the Scheduler task.

## OAuth connection failure
Confirm Client ID/Secret, redirect URI, account audience, provider API permissions and consent. The configured redirect URI must match exactly.

## Duplicate alias
Joomla requires unique article aliases. Review the event log and ensure duplicate-message/alias handling is enabled and appropriate for the intended workflow.

## Image or Read More issue
Confirm selected article media mode, image eligibility, body HTML and whether the active template is Helix Ultimate or standard Joomla.
