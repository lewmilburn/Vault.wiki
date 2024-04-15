# Server
Settings can be found in the settings.php file.
|Setting|Description|Accepted values|
|-------|-----------|---------------|
|`ENV`|The environment in which Vault will be used.|`DEV` or `PROD` (constants)|
|`STORAGE_TYPE`|The storage type to be used.|`FILESYSTEM` or `DATABASE` (constants)|
|`ALLOW_REGISTRATION`|Whether or not to allow registration of additional users.|`true` or `false` (booleans)|
|`USERS_FILE`|The file used to store user data (if `STORAGE_TYPE` set to `FILESYSTEM`)|String|
|`DEFAULT_USER`|The default (admin) user account|String|
|`SECURE_LOCATION`|Where the Vault files will be stored (if `STORAGE_TYPE` set to `FILESYSTEM`). Should not be accessible on the web.|String|
|`FILE_SEPARATOR`|The separator to be used in Vault files. If you change this it will break existing Vaults.|String|
|`DB_HOST`|Database hostname (if `STORAGE_TYPE` set to `DATABASE`)|String|
|`DB_NAME`|Database name (if `STORAGE_TYPE` set to `DATABASE`)|String|
|`DB_USER`|Database username (if `STORAGE_TYPE` set to `DATABASE`)|String|
|`DB_PASS`|Database password (if `STORAGE_TYPE` set to `DATABASE`)|String|
|`DB_PORT`|Database port (if `STORAGE_TYPE` set to `DATABASE`)|Integer|
|`DB_PREFIX`|Database prefix (if `STORAGE_TYPE` set to `DATABASE`)|String|

# Client
## Vault
|Setting|Description|Accepted values|
|-------|-----------|---------------|
|`SYNC_SERVER_URL`|The URL to the Sync Server (e.g. https://example.com).|String|
|`ALLOW_OFFLINE_MODE`|Whether or not to allow offline mode.|`true` or `false` (booleans)|
|`FORCE_OFFLINE_MODE`|Whether or not to force offline mode.|`true` or `false` (booleans)|
## App
|Setting|Description|Accepted values|
|-------|-----------|---------------|
|`WINDOW_WIDTH`|The width of the application window. (Default: 100%)|Any valid size (integer, percent, etc.)|
|`WINDOW_HEIGHT`|The height of the application window. (Default: 100%)|Any valid size (integer, percent, etc.)|
|`CACHE_ENCRYPTION_METHOD`|The method of encryption to be used by the offline cache.|Currently only "AES-256-GCM" is supported.|