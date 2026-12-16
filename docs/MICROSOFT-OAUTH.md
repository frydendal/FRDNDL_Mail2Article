# Microsoft OAuth 2.0 setup

1. Create/select an app registration in Microsoft Entra admin center.
2. Add the exact redirect URI displayed by Mail2Article.
3. Configure supported account types for the intended audience (personal Microsoft accounts, organizational accounts, or both).
4. Create a client secret and store its value securely.
5. Configure the required Microsoft Graph mail read permissions and grant consent as required by the tenant.
6. Enter Client ID, Client Secret and tenant/account settings in Mail2Article.
7. Complete the Microsoft connection flow and verify the connected mailbox.
8. Test retrieval of a controlled message before enabling the scheduled task.

Microsoft tenant policy, consent and app registration settings can restrict personal or organizational accounts. Never commit secrets or tokens.
