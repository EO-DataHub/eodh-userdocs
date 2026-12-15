# Signing in with a passkey

A passkey lets you sign in to EO DataHub with your fingerprint, face or device PIN. It is stored by your device or password manager, for example iCloud Keychain or Google Password Manager, which can make it available on your other devices.

You add a passkey to an existing account after you sign in. You cannot use one to create an account: create your account with Google, Microsoft or GitHub first, as described in [Creating a user account](user-accounts.md). Signing in with Google, Microsoft or GitHub keeps working after you add a passkey.

## Add a passkey when asked

If you have no passkey, you may see this page after you sign in.

![](../assets/gs_pk_pk1.png)

1. Select **Add a passkey**.
2. Check the **Passkey name**. It is filled in with your browser, system and the date, for example "Chrome on macOS, 1 Dec 2026". Change it if you like, so you can recognise the passkey later.
3. Select **Register** and follow the prompts from your browser or device.

![](../assets/gs_pk_pk2.png)

If you select **Cancel** on the setup page, you are signed in as normal.

If you are not ready, select **Not now** and you will be asked again after 30 days. Select **Don't ask again** if you do not want to be asked again. You can still add a passkey later from your account.

## Add a passkey later, or another one

You can add more than one passkey, for example one for each device or password manager you use.

1. Open the [Signing in page](https://eodatahub.org.uk/keycloak/realms/eodhp/account/account-security/signing-in) of your account, and sign in if asked.
2. In the **Passwordless** section, select **Set up Passkey**.
3. Check the **Passkey name**, select **Register** and follow the prompts.

![](../assets/gs_pk_pk3.png)

Each passkey is listed with its name and the date it was created. You cannot rename a passkey on this page.

## Sign in with a passkey

1. Select **Sign in** on the Hub homepage.
2. Select **Sign in with Passkey**, below the Google, Microsoft and GitHub buttons.
3. Choose your passkey and confirm with your fingerprint, face or device PIN.

Your browser may also offer your passkey as a suggestion when the sign in page opens. You can select it there instead.

## Remove a passkey

1. Open the **Signing in** page as described above.
2. In the **Passwordless** section, select **Delete** next to the passkey.
3. Select **Confirm deletion**.

This removes the passkey from your EO DataHub account. Your device or password manager may still keep a copy, which you can delete there.
