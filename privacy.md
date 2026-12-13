---
title: Vahan Tracker — Privacy Policy
---

# Privacy Policy

*Last updated: 14 December 2026*

Vahan Tracker is a Chrome extension that helps a team check the status of vehicle applications (hypothecation termination, transfer of ownership, hypothecation addition) on the Government of India's Vahan website, and record the results in the team's own Google Sheet.

## What the extension accesses

| Data | Why | Where it goes |
|---|---|---|
| **Your Google account email address** (Google scope `userinfo.email`) | To show which account is connected, and to write your email in the Sheet's "Checked By" and "Checking Now" columns so teammates know who checked a case | Only into the Google Sheet you connected |
| **The Google Sheet you connect or create** (Google scope `spreadsheets`) | To read the list of cases and write each case's result | Stays in that Google Sheet, in your Google account |
| **Vahan's application-status page** (`vahan.parivahan.gov.in`) | To fill in the vehicle or application number you listed, and read the status Vahan shows after **you** type the CAPTCHA | Results are written only to your Google Sheet |

The extension uses the `spreadsheets` permission only for the one Sheet you link in the side panel (or the new Sheet it creates for you when you ask it to). It does not list, open or change any other file in your Google account.

The extension never reads, guesses or fills the Vahan CAPTCHA.

## What is stored on your computer

Chrome's extension storage on your computer keeps the connected Sheet's ID and tab name, your email address, and the current run (the list of cases being checked and recent results shown in the side panel). Removing the extension, or pressing **Google से अलग करें** (disconnect) in the side panel, deletes the connection details.

## What we do not do

- There is **no Vahan Tracker server**. The extension talks only to Google (Sheets API, sign-in) and to the Vahan website, directly from your browser.
- We do not collect analytics, use cookies for tracking, show ads, or sell or share any data.
- No person at Vahan Tracker can see your Sheet or your Google data unless you share the Sheet with them yourself in Google Sheets.

## Google user data — Limited Use

Vahan Tracker's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Google user data is used only to provide the features described above, is not transferred to anyone else, is not used for advertising, and is not read by humans.

## Removing access

- Remove the extension from `chrome://extensions`, and/or
- Revoke Vahan Tracker's access at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

Data already written to your Google Sheet stays there; you control it like any other Sheet.

## Contact

Questions about this policy: write to the support email shown on Google's sign-in screen for Vahan Tracker, or to your team's admin.

---

## सार (हिंदी में)

- Extension आपका **Gmail पता** और **सिर्फ़ वही Google Sheet** इस्तेमाल करता है जो आप side panel में जोड़ते हैं।
- Vahan पर वह आपकी लिस्ट का गाड़ी नंबर भरता है और नतीजा पढ़कर उसी Sheet में लिखता है। **CAPTCHA कभी नहीं पढ़ता या भरता।**
- कोई Vahan Tracker server नहीं है; कोई analytics, ads या data बेचना नहीं।
- Access हटाने के लिए extension हटाएँ या [myaccount.google.com/permissions](https://myaccount.google.com/permissions) पर Vahan Tracker को हटाएँ।

[← इस्तेमाल करने का तरीका](./)
