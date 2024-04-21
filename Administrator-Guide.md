**This guide is a guide for the Vault Server. The Vault Client does not have any administrative functions and is managed by the user whose computer it is installed on.**

# Setup
## Minimum System Requirements
| Software | Version  |
|----------|----------|
| Apache Web Server | >= 1.3.9 |
| PHP | >= 8     |
| Sodium (PHP Extension) | >= 1.0.10 |
| mysqli (PHP Extension) | PHP Bundled Version |
| json (PHP Extension) | PHP Bundled Version |

## Recommended System Requirements
| Software | Version  |
|----------|----------|
| LiteSpeed Web Server | >= 5.4.12 |
| PHP | >= 8.3   |
| Sodium (PHP Extension) | PHP Bundled Version |
| mysqli (PHP Extension) | PHP Bundled Version |
| json (PHP Extension) | PHP Bundled Version |

## How to setup Vault Server
> ⚠️ Your administrator account is the superuser of Vault. It must have a secure password and you shouldn't use it as your personal account if you are running a publicly accessible instance of Vault.
1. Upload the Vault Server to your web server ensuring the .htaccess file is also uploaded. (This is everything in the /Web folder of this repository)
2. Enter a username and password, ensuring the password is at least 8 characters with at least one uppercase, one lowercase, one number, and one special character.
3. Scan the QR code with the Google Authenticator app on your phone.
4. Check the settings are correct BEFORE entering your two-factor code as it may expire.
5. Enter your two-factor authentication code.
6. Click the button at the very bottom of the page.

# Change Server Settings
1. Log in to your administrator account.
2. When on the dashboard, click the cog icon in the sidebar to go to the settings page.
3. Modify the settings as you see fit.

## Change storage type
Vault does not have a way to transfer data between storage types, whilst it is possible to change we recommend sticking with the one you chose when you setup Vault.

If you would like to migrate, you'll have to manually copy and paste the encrypted Vault data to the new storage. Please be aware that due to whitespace characters that may be present in the Vault, some data may be lost.