# Gather

Gather is a lightweight, browser-based tool for preparing personalized Telegram group invitations from a CSV contact list. The CSV is processed locally in your browser; the app does not upload contacts to a server.

## Getting started

1. Open `index.html` in a modern web browser.
2. Select or drag in a `.csv` file containing a header row and contact rows.
3. Choose the column that contains phone numbers.
4. Paste your Telegram group invite link.
5. Confirm that you have permission to contact the people in the list.
6. Select **Prepare invitations**.
7. Copy messages individually, copy them all, or download them as a CSV.

No installation, account, or build step is required.

## CSV format

The first row should contain column headings. A phone column named `phone`, `phone number`, `mobile`, `mobile number`, `telephone`, `tel`, or `number` is detected automatically when possible. You can select another column in the app if needed.

For personalized greetings, include a `name`, `full name`, `contact`, or `first name` column. The app keeps phone values as text, so international prefixes and leading zeros are preserved when they are present in the CSV.

Example:

```csv
name,phone
Ada,+254712345678
Sam,+14155550123
```

The app accepts CSV files up to 10 MB. Phone values are considered valid when they contain 7 to 15 digits after punctuation is removed. This is a basic format check, not a check that a number is active or belongs to a Telegram account.

## Telegram invitations

The app creates a personalized message containing the supplied group link. It does not send messages, contact people, or add members automatically. A basic Telegram bot cannot add arbitrary users to a group using only their phone numbers. Send invitations individually through a channel you choose, and only contact people who have agreed to receive them.

Use an invite link copied from your Telegram group settings. The app accepts `https://t.me/` links.

## Privacy

CSV parsing, phone validation, and message generation happen in the browser. The contact list is not transmitted to a backend. The downloaded invitation CSV contains the names, phone numbers, and generated messages, so store and share that file with care.

## Project files

- `index.html` — the complete app, including its styles and browser-side logic.
- `README.md` — this guide.
