# GitHub publication status — 0.4.8

Repository: https://github.com/frydendal/FRDNDL_Mail2Article
Default branch: main
Last verified source commit: 992f6391e91f201ae3e2664369d1e99964e9599b375bc7028e89faf6dc4f558c

## Published to main
- Project README and feature overview.
- Changelog and release notes.
- Configuration, installation, upgrade and provider setup guides.
- Scheduler/cron, media/Read More, security and troubleshooting guides.
- Joomla Update System feed `update.xml`.

## Important release limitation
The actual binary installer package has not been attached to a GitHub Release yet. The file at `dist/FRDNDL_Mail2Article_0.4.8.zip` is a placeholder pointer file and is NOT an installer.

No stable tag or GitHub Release should be created until the exact installable ZIP has been uploaded as a release asset, and its SHA-256 verified. Then test Joomla Update System end-to-end.

The supplied JED Checker screenshot for the 0.4.8 installation shows 20 PHP GPL header warnings and one Update Server Requirement item. Live tests are still required for standard Joomla media mode, provider OAuth/IMAP, mobileconfig, Joomla Scheduler cron, clean install/upgrade and GitHub-based Joomla updates.
