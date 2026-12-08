# BYD Shark 6 — Malaysia Interest & Booking Site (EV Supreme)

A single-file, mobile-first interest registration site for the BYD Shark 6, built for EV Supreme.
Bookings are delivered to your WhatsApp with one tap — no server, no database, no monthly cost.

**Live:** https://freshnewjeans.github.io/evsupreme-shark6/

---

## 1. Turn on the booking line (1 minute)

Open `index.html`, find the `CONFIG` block near the bottom (around line 800, inside `<script>`):

```js
const CONFIG = {
  whatsapp: "60123456789",   // <-- replace with the real EV Supreme WhatsApp number
  emailBackup: "",           // <-- optional: your email for a backup copy
  company: "EV Supreme"
};
```

Rules for the number:

- International format, **digits only**, no `+`, no spaces, no dashes.
- `012-345 6789` becomes `60123456789`.
- Save, commit and push. GitHub Pages redeploys in about 30 seconds.

While the number is still the placeholder, the site shows an amber "setup in progress" notice and
does **not** open WhatsApp — so you can't accidentally share a dead form.

### Optional email backup

Set `emailBackup: "you@evsupreme.com"`. Every submission is then also emailed to you through
FormSubmit, which needs no account. The **first** submission triggers a one-time activation email —
click the link inside it once, and all future bookings arrive automatically.

---

## 2. Receiving the booking

The visitor fills the form, taps **Send my interest via WhatsApp**, and their WhatsApp opens with a
ready-made message:

```
*BYD SHARK 6 — REGISTRATION OF INTEREST*
Ref: EVS-S6-0812-A4KQ

Name: Ahmad bin Ali
WhatsApp: 012-345 6789
State: Johor    Area: Kluang
Preferred variant: Shark 6 Premium
Preferred colour: Pearl White
Buying timeframe: 1–3 months after launch
```

They press send; the message lands on your phone. The reference code lets you track the lead.

---

## 3. Adding the EV Supreme bank account (optional)

The site deliberately does **not** publish any account number yet. Collecting deposits on a public
page is the fastest way to attract a scam clone, so the current flow is:

1. Customer registers interest.
2. Your advisor replies on WhatsApp and issues the booking in writing.
3. Payment goes to the official company account.

If you still want bank details on the page, add a payment block and always state:
"EV Supreme will never request payment through any other channel." Never accept a screenshot
receipt as proof of payment without checking the bank statement.

---

## 4. Local development

```bash
# any static server works
python -m http.server 8080
# open http://localhost:8080
```

No build step, no dependencies. Everything is inline in `index.html`; images live in `assets/`.

---

## 5. Structure

```
index.html      the entire site (HTML + CSS + JS, no dependencies)
assets/         hero, exterior and interior photography
```

## 6. Deploying updates

```bash
git add -A
git commit -m "your change"
git push
```

GitHub Pages rebuilds automatically. To use a custom domain (e.g. `shark6.evsupreme.my`), add a
`CNAME` file containing the domain, then point a CNAME DNS record at `freshnewjeans.github.io`.

---

Designed & Created by Kevin Lim Fung Yen