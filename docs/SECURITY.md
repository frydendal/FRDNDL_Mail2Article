# Security and sender authorization

- Configure trusted sender allowlists and trusted Authentication-Results sources carefully.
- Sender authorization and Joomla author lookup are separate operations.
- An allowlisted sender without a matching Joomla user is imported unpublished.
- Reject non-allowlisted or unauthenticated messages according to configured policy.
- Keep OAuth client secrets, passwords and refresh tokens out of source control and logs.
- Use HTTPS for provider connections and secure credential storage.
- Apply least privilege to Joomla users and mail-provider app permissions.
