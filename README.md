# Reagan's Lead Board

An Android app for pitching websites to supermarkets, restaurants and schools around Nairobi. It is built from the same layout as the Nairobi Lead Board: a daily queue, one-tap WhatsApp pitches, follow-ups, a reply kit and deal tracking.

## Get the app on your phone

1. Open the **Releases** page of this repository on your Android phone (the GitHub app or a browser where you're signed in).
2. Download **ReagansLeadBoard.apk** from the newest build.
3. Open the file. If Android asks, allow installing apps from this source, then tap **Install**.

Every push to `main` builds a new APK automatically (see the **Actions** tab). Installing a newer build over the old one keeps your saved progress.

## What's inside

- **275 real businesses around Nairobi** from the goafricaonline.com and businesslist.co.ke Kenya directories:
  - 155 supermarkets, minimarts, greengrocers and wholesalers (big chains that already have websites are left out)
  - 100 restaurants, fast-food spots, cafés and lounges (big chains such as Artcaffé, Java, KFC and Pizza Inn are left out)
  - 20 private schools and kindergartens
- **Instagram DM option**: if a number isn't on WhatsApp, tap **✕ No WhatsApp** and the lead moves to the **IG DMs** tab. Tap **Find on Instagram**, paste their handle, then **Instagram DM** copies your message and opens the DM. Tap **Mark DM sent** when done.
- **Ready WhatsApp messages** for each type of shop, built around the six offers below. Edit them in the app under *Your details & message for each type*.
- **Tabs**: Today, Follow-ups (with next-contact dates and notes), Replied, Won (with service sold and amount), Messaged, IG DMs, Closed, All. Filter by supermarkets, restaurants & lounges, or schools.
- **Reply kit** with answers to common questions (price, how customers pay, "we already have a website", flyers, yes/no, follow-up).
- **Backup & restore**: progress is saved on the phone. Copy or share a backup before uninstalling or changing phones. Leads can also be copied as CSV for Google Sheets.

## The six offers

| # | Offer | Turnaround | Starter rate |
|---|---|---|---|
| 1 | One-Page Promo or Bio Site | 2 to 4 days | KES 10,000 - 18,000 |
| 2 | Standard Business Website | 1 to 2 weeks | KES 20,000 - 35,000 |
| 3 | WhatsApp Order or Booking Site (Till/Paybill at checkout) | 1 to 2 weeks | KES 25,000 - 45,000 |
| 4 | Website Refresh and Speed Fix | 3 to 5 days | KES 12,000 - 25,000 |
| 5 | Pitch Decks, Flyers and Business Proposals | 2 to 4 days | KES 5,000 - 15,000 |
| 6 | Monthly Updates and Care | monthly | KES 3,000 - 5,000 / month |

## Project layout

- `www/index.html` is the whole app (HTML, CSS and JavaScript, works offline).
- `www/leads.js` is the lead list. Add more rows in the same format and push to get a new APK.
- `capacitor.config.json` and `package.json` wrap the page as an Android app with [Capacitor](https://capacitorjs.com).
- `assets/` holds the app icon and splash screen.
- `keystore/debug.keystore` is a debug signing key (password `android`). Keeping it fixed lets each new APK install over the last one. Swap in a private release key before publishing on the Play Store.
