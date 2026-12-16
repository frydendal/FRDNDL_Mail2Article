# Standard IMAP and Apple mobileconfig

## Manual IMAP
Configure the IMAP host, port, encryption mode, username, password and mailbox folder in the Scheduler task. Prefer TLS. Use the provider's correct hostname and credentials.

## Apple mobileconfig
Choose Apple mobileconfig as the IMAP configuration method, import the profile file and select the imported profile. Review the parsed host, port, security mode, username and folder before saving. Enter the mailbox password separately if it is not present in the profile.

A mobileconfig profile is only a way to import IMAP settings; it does not change the underlying mail retrieval protocol.
