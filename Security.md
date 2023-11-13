# Vault Web
## HTTP vs HTTPS
Vault Web requires a HTTPS connection whilst in production environment. This is not enforced in developer environment.
Using HTTP is dangerous, as it exposes your data to anyone who might be watching.
Vault should always run in production environment unless you absolutely need to run it in developer mode.