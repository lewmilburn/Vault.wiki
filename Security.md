# Using Vault securely.
You should only manage a Vault installation if you have a knowledge of computer security. This is because Vault is only as secure as the computer it's on. You must ensure that your operating system is updated regularly, and I'd recommend limiting who can access the website on the server configuration. If you're using Vault as an in-house system and don't require remote access, you should block whichever port Vault is running on via your router or firewall.

Whilst Vault is designed and rigorously tested with common attacks in mind, as with any software, I can't guarantee this.

You should have a monitoring system in place to monitor and check for any malicious activity on the server, as Vault is unable to do this and will not detect nor stop any malicious activity.

You should:
* Ensure your system is up-to-date
* Use a strong password for the administrator account
* Do not add any untrusted code in the system's source code or JavaScript console.
* Use a trusted host with security credentials.
* Block whatever port Vault is running on from outside access if you're only using it in-house and don't require remote access.

# Is my data secure?
Your passwords and Vault data is encrypted with Authenticated Encryption with Associated Data (AEAD) encryption, this uses AES encryption (the U.S. military also uses this!) so your data is safe when held in Vault. With that being said, your master password is your encryption key. If your master password is known to someone else, they can access _everything_ in your Vault.

So, is your master password safe when held in Vault? Yes! Your master password is "hashed", this is a process of converting your master password into a string of letters and numbers that cannot be undone. It's a proven safe and secure method of storing passwords and all major companies use this. When you log in, we hash your submitted master password and compare it against the hashed one we've stored in Vault.

What about hackers? We can't guarantee the security of the physical server that Vault is hosted on, but we've done everything to secure the software itself. If a hacker is able to access Vault's files they're able to see your secure Vault in it's encrypted form (it looks something like this `P��im�[SEP]�_,��G2~���6��`, and can't be turned into your actual data without your master password) - and they can see your user information (it looks something like this `[{"user":"44ce9c5f","pass":"$2y$10$qvcG.ppApAlxkEVY3Hv2xuuK9F1rgMfbtUGNgHiC\/GHiH3aYtAro2","role":"1","secret":"G78EH4G78QAGH4A3","last_change":"2024-04-14 18:21"}]`, and can't be turned into your actual data as it uses hashing). I'm so confident in this system that (except from the secret) that's all actual information I used in my testing Vault.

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
