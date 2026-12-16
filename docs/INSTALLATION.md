# Installation and upgrade

## Fresh installation
1. Download the installable package ZIP from GitHub Releases.
2. In Joomla administrator select System → Install → Extensions.
3. Upload `FRDNDL_Mail2Article_0.4.8.zip`.
4. Confirm the package, component and task plugin are installed.
5. Configure a provider under Components → FRDNDL Mail2Article → Options / Settings.
6. Create a Scheduler task: System → Scheduled Tasks → Fetch mail and create articles.
7. Configure sender authorization, category, author/publication settings, limits and schedule.
8. Run the task manually and inspect Recent activity.

## Upgrade
1. Back up the Joomla database and site files.
2. Install the new full package ZIP over the existing installation.
3. Confirm component and task plugin versions match.
4. Confirm existing Scheduler task and provider settings remain intact.
5. Run a connection test and a controlled mail import.

Do not uninstall the package when upgrading; uninstalling can remove settings and task records.
