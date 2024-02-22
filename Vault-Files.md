# [user].vault
The .vault filetype contains your encrypted password vault if filesystem storage is used. Vault files are completely encrypted.
Example: `���.d��ފ3���,��.s�`

# [user].cache
The .cache file contains an offline version of the encrypted vault with a checksum to compare when synchronised with the server. Cache files are partially encrypted and are saved in JSON format.
Example: `{"data":"YOUR-ENCRYPTED-DATA","checksum":"DATA-CHECKSUM"}`

# users.json
This file contains user information. Passwords are hashed.
Example: `[{"user":"USER-ID","pass":"HASHED-PASSWORD"}]`

# run.json
This file is used to check if Vault has been setup yet.