# Client
The Vault Client is designed to automatically attempt to recover from any problems that it may encounter by attempting a different course of action. For example if it tries to read a file that doesn't exist, it will create it first then return null which will be handled by whatever function called it. If Vault is unable to recover from an issue for any reason, or an unexpected error happens, you'll see a popup message with an error code in it (it looks like this: `Vault Error (12)`), below is a list of all the error codes and what you can do to fix it.

Typically, restarting Vault will resolve the issue - if that doesn't work, check below for other fixes.

| Error Number | Description | How to fix |
| --- | --- | --- |
| 0 (a and b) | Vault encountered an error whilst reading the cache file, you should get some more information in the popup message. | Restarting Vault should fix this issue. Please check that Vault has permissions to access this area of your filesystem. |
| 1 | Vault encountered an error whilst reading the cache file, you should get some more information in the popup message. | Restarting Vault should fix this issue. Please check that Vault has permissions to access this area of your filesystem. |
| 2 | Vault was unable to create your cache file. | Please check the folder listed in the popup exists and is writeable. |
| 3 | Vault encountered an error whilst trying to delete a file. | Delete the file yourself (it should be in the popup), then restart Vault. |
| 4 | Vault encountered an error whilst trying to identify if a file exists or not. | Restart Vault, please check that Vault has permissions to access this area of your filesystem. |
| 5 | Vault first attempted to read a file that doesn't exist, then it tried to recover from this by creating the file, but was unable to. | Please check that Vault has permissions to access this area of your filesystem. |
| 6 | Vault was unable to create your settings file. | Please check that Vault has permissions to access this area of your filesystem. |
| 7 | Vault was unable to load your user information due to an exception. | Please check that Vault has permissions to access this area of your filesystem. |
| 8 | Vault first attempted to read your user data file that didn't exist, then it tried to recover from this by creating the file, but was unable to. | Please check that Vault has permissions to access this area of your filesystem. |
| 9 | Vault was unable to save your user information to file. | Please check that Vault has permissions to access this area of your filesystem. |
| 10 | Vault was unable to create a crucial configuration file, this may result in Vault being stuck in a setup loop. | Please check that Vault has permissions to access this area of your filesystem. If you're unable to resolve this by permissions, go to Vault's data folder (Windows: %appdata%/vault) and create a file named vault.json then restart Vault. The file can be empty. |
| 11 | Vault was unable to create a crucial configuration file, this may result in Vault being stuck in a setup loop. | Please check that Vault has permissions to access this area of your filesystem. If you're unable to resolve this by permissions, go to Vault's data folder (Windows: %appdata%/vault) and create a file named vault.json then restart Vault. The file can be empty. |
| 12 | Vault was unable to read your settings file for some reason. | Restarting Vault should fix this issue. If this doesn't work close Vault, go to Vault's data folder (Windows: %appdata%/vault) and delete settings.json & vault.json then restart Vault. |
| 13 | There's something wrong with your settings, this may be due to conflicting or incorrect values. | You'll be prompted to check and change your settings then restart Vault. |
| 14 | Vault encountered an error whilst trying to retrieve your Vault due to a misconfiguration with your cache. | Restarting Vault will typically fix this issue. If this doesn't work, open settings and click "Reset Local Storage", then restart Vault. |
| 15 | Vault encountered an error whilst trying to retrieve your Vault due to a misconfiguration with your cache. | Restarting Vault will typically fix this issue. If this doesn't work, open settings and click "Reset Local Storage", then restart Vault. |
| 16 | Vault encountered an error whilst trying to retrieve your Vault due to a misconfiguration with your cache. | Restarting Vault will typically fix this issue. If this doesn't work, open settings and click "Reset Local Storage", then restart Vault. |
| 17 | Vault encountered an error whilst trying to retrieve your Vault due to a misconfiguration with your cache. | Restarting Vault will typically fix this issue. If this doesn't work, open settings and click "Reset Local Storage", then restart Vault. |
| 18 | Vault was unable to create your cache file due to an unexpected error. | Please check the popup for more information, and check that Vault's data folder is accessible to Vault. |