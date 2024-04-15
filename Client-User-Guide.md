# Installation and Setup

## Windows
1. Open the Vault exe.
2. Follow the instructions on-screen until Vault is installed.
3. Vault should open when it's installed, you'll see a screen asking you to verify your settings.
4. Click "Edit settings"
5. Enter the URL to your Vault Server, change any other settings you wish, then click save.
6. When prompted, restart Vault.

## macOS
1. Open the Vault DMG.
2. Drag-and-drop the Vault icon to the Applications icon.
3. Open Vault, you'll see a screen asking you to verify your settings.
4. Click "Edit settings"
5. Enter the URL to your Vault Server, change any other settings you wish, then click save.
6. When prompted, restart Vault.

# Logging in
> You can't register on the Client. You'll need to have already [registered on the Vault Server](https://github.com/lewmilburn/Vault/wiki/Server-User-Guide#creating-an-account) before you can log in.
1. Enter your username and password.
2. Enter your two-factor authentication code.
3. Click log in.

# Using Vault offline
> This feature only works if you are offline or the VAULT.FORCE_OFFLINE_MODE setting is enabled.
1. Open Vault when offline.
2. Click "Continue Offline"
3. Vault will load your offline cache from your saved security key.
You can edit your passwords offline, but you cannot create or delete passwords unless you're not using a server and the VAULT.FORCE_OFFLINE_MODE setting is enabled.

# Sync Mismatch
If you've edited your Vault on the Server's web interface or you've edited your passwords offline your cache and the Vault Server will be out-of-sync, this may cause a "Sync Mismatch" message to appear on your screen.

You should decide which version of your Vault you'd like to keep.

1. If you've edited from the Vault Server's interface, you'll want to click "Keep Remote Changes", this keeps the changes that are on the Vault Server and resets your local cache to match the online changes.
2. If you've edited offline, you'll want to click "Keep Local Changes", this keeps the changes that are on your local machine's offline cache and resets the Vault Server to match your local changes.

There's currently no way to keep selected changes from both locations.

# Vault Errors
If you see a popup that says "Vault Error", the software has encountered a fatal error that it was unable to correct itself. Vault will attempt to do a task in another way if it is unable to complete it before telling you that it has encountered an error. You should restart Vault to resolve this. If it is still showing up please reinstall Vault.

# Managing your account
You cannot manage, reset, or delete your account from the Vault Client. Please [do this on the Vault Server](https://github.com/lewmilburn/Vault/wiki/Server-User-Guide#managing-your-account).