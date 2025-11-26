## Overview

**GateKeeper** is a targeted web attack tool designed to perform dictionary attacks (brute-force) against HTML-based login forms.

While tools like Hydra or Burp Suite are industry standards, GateKeeper demonstrates the underlying Python logic of automating HTTP `POST` requests to bypass authentication mechanisms. It iterates through a user-supplied password list, submits the credentials to the target form, and analyzes the server's response to determine success.

## Features

-   **Customizable Payload:** Sends standard `application/x-www-form-urlencoded` POST requests.
-   **Failure Detection:** Uses a user-defined "Error String" (e.g., "Incorrect password") to verify if a login attempt failed. If the string disappears, the tool assumes success.
-   **Real-time Feedback:** Displays the currently tested password without spamming the console (using stdout flushing).
-   **Lightweight:** Built with `requests` for speed and simplicity.

## Requirements

-   Python 3.x
-   `requests`
-   `colorama`

Install dependencies:
```bash
pip install requests colorama
Usage
1. Inspect the Target Before running, you must open the target website in your browser, press F12 (Developer Tools), and find the name attributes of the username and password input fields. Example for testphp.vulnweb.com: Username field is uname, Password field is pass.

2. Update Payload (Important) Edit the data_payload dictionary in login_bruteforce.py to match your target's specific input names.

3. Run the Tool

Bash

python login_bruteforce.py -u [http://testphp.vulnweb.com/userinfo.php](http://testphp.vulnweb.com/userinfo.php) -l test -w wordlist.txt -e "logging you in"
Arguments:

-u: The URL where the form submits data (Action URL).

-l: The username to attack.

-w: Path to the password list.

-e: A specific text string that appears on the page when login fails (or succeeds, depending on logic).

Logic Note
The tool works on a Negative Match principle:

It knows what a failed login looks like (e.g., the page says "Wrong Password").

If it sends a password and the response does NOT contain "Wrong Password", it assumes the login was successful.

Disclaimer
This tool is for educational purposes only. Unauthorized brute-forcing of web accounts is illegal.