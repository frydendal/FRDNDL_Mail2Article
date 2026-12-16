# Google OAuth 2.0 setup

1. Open Google Cloud Console and select/create the FRDNDL Mail2Article project.
2. Enable the Gmail API.
3. Configure Google Auth Platform branding and audience.
4. If the OAuth app is in Testing, add each test mailbox as a test user. For production, review Google's app publishing and verification requirements.
5. Create an OAuth client of type Web application.
6. Add the exact redirect URI shown by the Mail2Article Google Workspace Settings screen in Joomla. Do not copy a redirect URI from another hostname.
7. Copy Client ID and Client Secret into Components → FRDNDL Mail2Article → Options / Settings.
8. Save, then open Google Workspace Settings and use Connect Google Workspace mailbox.
9. Confirm the intended mailbox is listed as connected.

Never commit Client Secrets, access tokens, refresh tokens or mailbox data to GitHub.
