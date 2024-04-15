# Server
When Apache is configured correctly this file is not accessible from the web.
## [user].vault
The .vault filetype contains your encrypted password vault if filesystem storage is used. Vault files are completely encrypted.

Example: `���.d��ފ3���,��.s�`

## users.json
This file contains user information. Passwords are hashed.

Example: `[{"user":"USER-ID","pass":"HASHED-PASSWORD"}]`

## run.json
This file is used to check if Vault has been setup yet.

Example: `{"config": true}`

# Client
## [user].cache
The .cache file contains an offline version of the encrypted vault with a checksum to compare when synchronised with the server. Cache files are partially encrypted and are saved in JSON format.

Example: `{"data":"YOUR-ENCRYPTED-DATA","checksum":"DATA-CHECKSUM"}`

## settings.json
Contains the settings that Vault will use.

Example: `{
    "VAULT": {
        "SYNC_SERVER_URL": "https://localhost",
        "ALLOW_OFFLINE_MODE": true,
        "FORCE_OFFLINE_MODE": false
    },
    "APP": {
        "WINDOW_WIDTH": "800",
        "WINDOW_HEIGHT": "600",
        "CACHE_ENCRYPTION_METHOD": "AES-256-GCM"
    }
}`

## vault.json
This file is used to check if Vault has been setup yet.