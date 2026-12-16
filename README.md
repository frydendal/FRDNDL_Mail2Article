# FRDNDL Mail2Article 0.4.8

Joomla 6 package that imports approved email messages as Joomla articles through Joomla Scheduled Tasks.

## Package contents
- `com_mail2article`: administrator component, configuration, dashboard and activity history.
- `plg_task_mail2article`: Scheduler task that fetches and processes mail.

## Supported mail providers
- Google Workspace and Gmail via Google OAuth 2.0 / Gmail API.
- Microsoft Outlook.com, Hotmail and Microsoft 365 via Microsoft OAuth 2.0 / Microsoft Graph (subject to Entra app configuration and permissions).
- Standard IMAP using mailbox credentials and TLS.
- Apple `.mobileconfig` import to prefill an IMAP profile.

## Article handling
- Approved email messages are converted into Joomla articles.
- HTML body and inline images are preserved.
- The first eligible image can be assigned as the featured image.
- Helix Ultimate Blog Media and standard Joomla Images and Links modes are supported.
- Optional Joomla Read More marker after the first meaningful paragraph.
- An allowed sender without a matching Joomla user is imported as an unpublished article.
- Sender authorization is separate from Joomla author lookup.

## Requirements
- Joomla 6.x.
- PHP version supported by the installed Joomla 6 release.
- PHP IMAP extension when using standard IMAP.
- Outbound HTTPS access to the selected provider.
- Joomla Scheduler runner configured with server cron or Web Cron.

## Install
1. Download the installable package ZIP from GitHub Releases.
2. In Joomla administrator open System → Install → Extensions.
3. Upload `FRDNDL_Mail2Article_0.4.8.zip`.
4. Configure provider credentials in Components → FRDNDL Mail2Article → Options / Settings.
5. Create the task in System → Scheduled Tasks → Fetch mail and create articles.
6. Configure its provider and schedule. Ensure Joomla Scheduler is regularly invoked.
7. Run once manually and inspect Recent activity.

## Guides
- [Installation and upgrade](docs/INSTALLATION.md)
- [Configuration overview](docs/CONFIGURATION.md)
- [Google OAuth](docs/GOOGLE-OAUTH.md)
- [Microsoft OAuth](docs/MICROSOFT-OAUTH.md)
- [IMAP and mobileconfig](docs/IMAP-MOBILECONFIG.md)
- [Scheduler and cron](docs/SCHEDULER-CRON.md)
- [Article media and Read More](docs/ARTICLE-MEDIA.md)
- [Security and sender authorization](docs/SECURITY.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Release and Joomla updates](docs/RELEASES-AND-UPDATES.md)
- [Release checklist](docs/RELEASE-CHECKLIST.md)

## Joomla Update System
The package manifest registers the feed at:
`https://raw.githubusercontent.com/frydendal/FRDNDL_Mail2Article/main/update.xml`

The feed points at the ZIP attached to GitHub Release `v0.4.8`. The feed becomes operational only after both the `update.xml` file and exact release asset are published and verified.

## Languages
Danish (`da-DK`) and English (`en-GB`). Keep key sets synchronized in `.ini` and `.sys.ini` files.

## License
GNU General Public License version 2 or later. See [LICENSE.txt](LICENSE.txt).
