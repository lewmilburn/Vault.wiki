# Setup
> ⚠️ Your administrator account is the superuser of Vault. It must have a secure password and you shouldn't use it as your personal account if you are running a publicly accessible instance of Vault.

# Change Server Settings
1. Log in to your administrator account.
2. When on the dashboard, click the cog icon in the sidebar to go to the settings page.
3. Modify the settings as you see fit.

## Change storage type
Vault does not have a way to transfer data between storage types, whilst it is possible to change we recommend sticking with the one you chose when you setup Vault.

If you would like to migrate, you'll have to manually copy and paste the encrypted Vault data to the new storage. Please be aware that due to whitespace characters that may be present in the Vault, some data may be lost.