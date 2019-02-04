# login.sh

**short explanation:** This script gives you a session-key (or token) generated from your account credentials.

**When should I use it?:** The session-key is required for all other api requests. If you want to play around with the OBOOM-API [https://www.oboom.com/api/](https://www.oboom.com/api/) you will need your session-key as argument of (nearly) every request. My other scripts will also need the session-key so you should run this script first.

**What it does:** This script creates two files named `session.txt` and `account.txt`. In `session.txt` the current session-key is stored so that all my scripts can use it for their requests without you having to type it manually. The `account.txt` file stores your username, which is your email address, and your hashed password.

In addition, the current time is saved, because the session-key expires after 30 minutes (?).

If the script is started for the first time or there is no file with the name `account.txt`, the script asks for username and hashed password. To get this hash you should use another website or program. The hash is PBKDF2 with 1000 iterations and 16 byte key length. The salt is the password read from back to front. OBOOM accepts the hash only if all letters are lower case. To calculate the hash I used [http://anandam.name/pbkdf2/](http://anandam.name/pbkdf2/).

If the script was started before, a new session-key is created and written to the file `session.txt`.