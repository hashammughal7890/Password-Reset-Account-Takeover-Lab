# Password Reset Account Takeover Lab

A local, hands-on security lab that recreates a real, publicly disclosed
vulnerability class: **account takeover via a password-reset endpoint
that accepts the account email as either a single string or an array of
strings**, and delivers the same valid reset token to every address in
that array.

Built with Next.js. No real email is ever sent, nothing here talks to
the internet, and the only "victim" is an account you create yourself
inside the app.

---

## ⚠️ Disclaimer

This project exists to teach one specific bug class in a safe,
disposable environment. Run it only:

- against this local lab, on your own machine, or
- against a target where you have explicit, written authorization (for
  example, an in-scope asset on a bug bounty program).

Using this technique anywhere else is not covered by anything in this
repository.

---

## The vulnerability

**Class:** Account Takeover via Password Reset Without User Interaction
**Weakness:** CWE-640 (Weak Password Recovery Mechanism) combined with
CWE-915 (Improperly Controlled Modification of Dynamically-Determined
Object Attributes) — commonly known as mass assignment / parameter
pollution.

A password-reset endpoint should only ever accept **one, unambiguous**
email address. This lab's endpoint doesn't enforce that: it accepts the
email field as either a plain string or a JSON array of strings. When
it's given an array, it:

1. resolves the real account from whichever address in the array
   happens to be registered, and
2. generates **one** reset token for that account, then delivers it to
   **every** address in the array — including ones the real account
   owner never provided.

That means knowing a victim's registered email is enough to add your
own address into the same request and receive a fully valid
password-reset link for an account you don't own, with zero action
required from the victim.

---

## Features

- Full signup → login → forgot-password → reset flow, backed by a real
  (file-based) data store, not just front-end state
- The vulnerable endpoint can be exploited **two ways**:
  - typing the array payload straight into the plain email field
    (`["victim@example.com","attacker@example.com"]`) — no proxy needed
  - the realistic route: intercepting the request in **Burp Suite**,
    converting it to JSON, and editing the array by hand
- Two auto-populating mock mailboxes (victim / attacker) so you can see
  exactly who received the leaked reset link — no real email, ever
- A role banner that shows which side of the exploit the current
  browser session is on
- Strict, non-breaking field validation (name, email, password) on
  signup
- A dashboard that only shows the full vulnerability report when the
  account was actually logged into using a password that came out of
  the exploited reset flow — a normal login with the account's own,
  never-reset password always shows the plain victim view
- A "Reset lab" action that wipes all accounts, tokens, and mailboxes
  for a clean re-run

---

## Tech stack

- [Next.js](https://nextjs.org/) 14 (App Router)
- React 18
- Plain CSS (no UI framework)
- A flat JSON file (`data/db.json`) as the only "database" — intentional,
  since this is a teaching lab, not a production app

---

## Project structure

```
password-reset-ato-lab/
├── app/
│   ├── api/
│   │   ├── register/route.js        → signup, field validation, duplicate check
│   │   ├── login/route.js           → credential check, returns compromised flag
│   │   ├── forgot-password/route.js → THE VULNERABLE ENDPOINT
│   │   ├── reset-password/route.js  → consumes a token, sets new password
│   │   ├── inbox/route.js           → reads a mock mailbox by email
│   │   └── reset-lab/route.js       → wipes all lab data
│   ├── components/RoleBanner.js     → shows the active victim/attacker session
│   ├── register/page.js
│   ├── login/page.js
│   ├── forgot-password/page.js
│   ├── inbox/page.js
│   ├── reset-password/page.js
│   ├── dashboard/page.js            → victim view vs. full bug report view
│   └── page.js                      → redirects straight to /register
├── lib/
│   ├── db.js                        → file-backed data store helpers
│   └── paramParsing.js              → bracket-notation form parsing (user[email])
├── data/db.json                     → runtime data (git-ignored, auto-created)
└── README.md
```

---

## Getting started

### Requirements

- Node.js 18+
- (Optional, for the realistic exploit path) Burp Suite — already
  installed on Kali

### Install & run

```bash
npm install
npm run dev
```

Open **http://localhost:3000** — it redirects straight to the signup
page.

---

## Walkthrough

Use two separate browser profiles (a normal window + an incognito
window works fine) so the victim and attacker roles don't share login
state.

### 1. Register the victim

Go to `/register` and create an account with a real name, email, and an
8+ character password. The dashboard confirms the account exists, and
gives you two ways forward: **Log out**, or **Next step →** — both take
you to the attacker's side of the story.

### 2. Confirm the victim exists (as the attacker)

In your other browser profile, try registering with the **exact same
email**, using any random name/password. The app replies that an
account already exists — that's how an attacker confirms a target is
real without ever needing their password. A **Next step →** button
appears right after that error and takes you straight to the
forgot-password page, with the email pre-filled.

### 3. Trigger the bug

On `/forgot-password`, submitting the form normally — one plain email —
only ever reaches the victim's own mailbox. That's the expected,
non-buggy baseline.

To actually exploit it, either:

- **Quick way (for this lab):** type the array directly into the same
  field:
  ```
  ["victim@example.com","attacker@example.com"]
  ```
- **Realistic way:** intercept the request in Burp Suite, use Content-Type
  Converter (BApp Store) to convert the body to JSON, then change the
  email field from a string into an array with both addresses, and
  forward it.

### 4. Check the mailboxes

You're redirected to `/inbox`, where the **Victim mailbox** and
**Attacker mailbox** boxes load automatically. If the exploit worked,
both boxes contain the exact same password-reset link — a link the
attacker was never supposed to be able to see.

### 5. Take over the account

Open the reset link from the attacker's mailbox, set a new password,
then log in at `/login` with the victim's email and that new password.

### 6. See the report

A successful login with a password that came from the exploited reset
flow opens the full dashboard: a human-written vulnerability report
(summary, weakness, steps to reproduce, impact) plus a closing note.

> A normal login using the account's own, never-reset password always
> shows the plain victim dashboard instead — only a password that
> actually went through the vulnerable reset flow unlocks the report
> view.

---

## Resetting the lab

The dashboard's **Reset lab** button (on the report view) wipes every
account, token, and mailbox back to empty, so the whole walkthrough can
be run again from scratch.

---

## Publishing to GitHub

```bash
cd password-reset-ato-lab
git init
git add .
git commit -m "Initial commit: password-reset account takeover lab"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

`node_modules`, `.next`, and the runtime `data/db.json` are already
excluded via `.gitignore`.

---

## License

For educational use. Add a license of your choice if you plan to make
this repository public.
