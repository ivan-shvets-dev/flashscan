<img src="icon.png" width="88" alt="Flashscan icon">

# Flashscan: Document Scanner

Flashscan is an iPhone app for paperwork. You scan letters, bills and cards, and Flashscan keeps them organised on the iPhone and finds the dates that matter. You can ask it questions, and each answer shows the page it came from.

[App Store](https://apps.apple.com/app/id6822886027) · [Website](https://flashscan.demiocraft.pt)

- **Released:** 8 December 2026, on the App Store
- **Platform:** iPhone, iOS 26.5 or later
- **Languages:** English and Portuguese
- **Price:** free, with an optional Pro subscription

| Answer | Home | Library |
|---|---|---|
| <img src="screenshots/en/01-answer.webp" width="240" alt="An answer with its source page"> | <img src="screenshots/en/02-home.webp" width="240" alt="Home"> | <img src="screenshots/en/03-library.webp" width="240" alt="Library"> |

| Summary | Capture | Dates |
|---|---|---|
| <img src="screenshots/en/04-summary.webp" width="240" alt="Document summary"> | <img src="screenshots/en/05-capture.webp" width="240" alt="Capture"> | <img src="screenshots/en/06-dates.webp" width="240" alt="Document dates"> |

The screenshots come from the real app, with a sample library. Portuguese versions are in [`screenshots/pt`](screenshots/pt).

## What it does
- **Capture:** scans documents with the camera or imports PDFs and photos into a searchable library.
- **Dates:** finds due dates, expiry dates and renewals, and can add reminders to the calendar.
- **Answers with sources:** each answer quotes the page it came from, so you can check it.
- **Siri and widgets:** you can ask Siri, open a document from Spotlight, or see upcoming dates in a widget.
- **Privacy:** documents stay on the iPhone. The cloud assistant is optional, and only signed-in Pro users can use it.

## How it is built
- **App:** SwiftUI with Observation, and the Liquid Glass design of iOS 26.
- **Documents:** VisionKit and Vision for capture and text recognition, and PDFKit for the library and source pages.
- **On-device AI:** Apple's Foundation Models framework and NaturalLanguage for analysis without a server.
- **System features:** App Intents (Siri and Shortcuts), WidgetKit, Core Spotlight and EventKit.
- **Accounts and subscription:** Sign in with Apple and Google, and StoreKit 2. The server checks the subscription.
- **Backend:** Supabase, with Postgres row-level security and Edge Functions for the cloud assistant.
  - Quotas, kill switches and prompts come from a signed remote config, not from the app.

## My role
I led the product, the design, the iOS app and the backend. One other person also contributed to the code.

## Code
The source code is private. In an interview, I can show it and walk through it.

---
© 2026 Ivan Shvets (DemioCraft). All rights reserved. See [LICENSE](LICENSE).
