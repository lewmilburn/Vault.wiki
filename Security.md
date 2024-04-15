# Vault Server
## HTTP vs HTTPS
Vault Web requires a HTTPS connection whilst in production environment.
This is not enforced in developer environment.
Using HTTP is dangerous, as Vault is **not** end-to-end encrypted without HTTPS, therefore it exposes your data to anyone who might be watching.
Vault should always run in production environment unless you absolutely need to run it in developer mode.

## JavaScript Console
You should NOT enter ANY code into the JavaScript console that you do not recognise. This could expose your credentials and make you vulnerable to hackers.

# Vault Client
## JavaScript Console
You should NOT enter ANY code into the JavaScript console that you do not recognise. This could expose your credentials and make you vulnerable to hackers.

# General
## "I got it from the internet"
No! Don't ever use any code you've found online that's not come from the official channel, don't enter anything into the JavaScript console, input boxes, or files that you don't understand. We'll **NEVER** ask you to do this.

## Responsibility of Security
Per the Vault [License](https://github.com/lewmilburn/Vault/blob/main/LICENSE), you are responsible for _all_ security on your Vault installation and the physical server it is located on. Whilst we have checked and tested Vault for security issues, we cannot guarantee this.

Per the Vault [License](https://github.com/lewmilburn/Vault/blob/main/LICENSE), we (the contributors, authors, and owners of Vault) cannot  be held responsible for damaged.

Please see [our disclaimer for more information](https://github.com/lewmilburn/Vault/blob/main/DISCLAIMER.md).

## Securing your Installation
You should only use this software if you have knowledge of computer security and can assure the security of the server it is being hosted on. You will be responsible for any security breaches that occur as a result of this software or the server it is being hosted on.

You should have a monitoring system in place to monitor and check for any malicious activity on the server, as Vault is unable to do this and will not detect nor stop any malicious activity.

You should:
* Ensure your system is up-to-date
* Use a strong password for the administrator account
* Do not add any untrusted code in the system's source code or JavaScript console.
* Use a trusted host with security credentials.
