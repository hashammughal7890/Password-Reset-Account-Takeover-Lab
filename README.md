# Password Reset ATO Lab

Educational lab for learning password-reset account takeover via email array injection (mass assignment).

Not a real target. No real emails are sent. State is stored in a local JSON file.

## Flow

1. Register with the signup form (any valid name, email, 8+ character password). This is the victim account.
2. Try registering again with the same email, any name/password. The app confirms the account already exists — this is how the victim is confirmed.
3. Open Forgot your password and submit the victim's email as an array payload, either typed directly into the field (`["victim@example.com","attacker@example.com"]`) or by intercepting the request in Burp Suite and converting it to JSON.
4. Open Inbox. Both the victim and attacker mailboxes load automatically, and both contain the same reset link.
5. Open the reset link from the attacker's mailbox, set a new password, then log in with the victim's email and that new password.

## Session labels

- Normal login with the account's own, never-reset password → Victim account
- Login with a password set through the reset-password exploit → Attacker account (full report)

## Run

```bash
git clone https://github.com/hashammughal7890/password-reset-ato-lab.git
cd password-reset-ato-lab
```

Unzip the project file inside this folder, then move into the extracted folder:

```bash
unzip password-reset-ato-lab.zip
cd password-reset-ato-lab
```

Now install dependencies and run:

```bash
npm install
npm run dev
```

Open http://localhost:3000
