# Stable release checklist

## Confirmed from current materials
- [x] Package, component and task plugin manifests report version 0.4.8.
- [x] Danish and English language key sets match (61 component keys, 69 task plugin keys, 5 package keys).
- [x] Owner visually accepted Helix Ultimate Blog Media leading image and Read More behaviour on test05 (16 December 2026).
- [x] JED Checker screenshot shows green results for license tag, XML manifests/references, JEXEC, deprecated framework, error_reporting, encoding, JAMSS and language files.

## Open release gates
- [ ] Resolve/review 20 PHP GPL header warnings reported by JED Checker against the exact installer ZIP.
- [ ] Resolve the single Update Server Requirement item.
- [ ] Confirm standard Joomla Intro Image and Full Article Image with non-Helix template.
- [ ] Live-test Google Workspace/Gmail OAuth, Microsoft OAuth, manual IMAP and Apple mobileconfig.
- [ ] Verify allowed sender without Joomla user creates an unpublished article.
- [ ] Verify clean installation automatically installs/enables the task plugin and exposes its task type.
- [ ] Verify Joomla Scheduler/cron runs tasks and no PHP notices/warnings remain.
- [ ] Verify duplicate prevention, failure handling, attachments and activity history.
- [ ] Publish exact installer ZIP to GitHub Release and update.xml to main.
- [ ] Verify Joomla discovers and installs update from GitHub.

Do not label the release stable until open release gates have evidence.
