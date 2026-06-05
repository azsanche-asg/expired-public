# Expired

![Expired logo](assets/logo-expired.png)

**A local-first iPhone app for finding temporary utility photos before they become clutter.**

This repository is a public showcase. The production source code is private.

No private source code, secrets, signing assets, or proprietary implementation files are included. Screenshots use simulator/demo-safe content only.

## Screenshot Gallery

| Onboarding | Scanner | Tracking |
| --- | --- | --- |
| ![Expired onboarding screenshot](assets/screenshots/01-onboarding.png) | ![Expired scanner screenshot](assets/screenshots/02-scanner.png) | ![Expired tracking screenshot](assets/screenshots/03-track-and-expire.png) |

| Review | Delete Confirmation | Privacy | Pro |
| --- | --- | --- | --- |
| ![Expired review screenshot](assets/screenshots/04-review.png) | ![Expired delete confirmation screenshot](assets/screenshots/05-confirm-delete.png) | ![Expired privacy screenshot](assets/screenshots/06-privacy-on-device.png) | ![Expired paywall screenshot](assets/screenshots/07-paywall.png) |

## Overview

Expired helps people review photos that are useful briefly and then easy to forget: screenshots, QR codes, receipts, passes, text-heavy images, and other utility photos. The product is designed around calm cleanup instead of automatic deletion.

Expired is designed as a local-first iPhone app. Photos are not uploaded. No account is required. Deletion is review-first and requires user confirmation.

## Key Features

- On-device photo scanning with PhotoKit permission boundaries.
- Temporary utility-photo detection for screenshots and text-heavy images.
- QR, barcode, and pass-style suggestions.
- Receipt and document-style suggestions.
- Tracking and expiration workflow for items worth reviewing later.
- Calm local reminders.
- Review-first deletion with explicit user confirmation.
- Smart Suggestions where Apple Intelligence and the Foundation Models framework are available.
- One-time Pro unlock with no subscription.

## Tech Stack

- Swift and SwiftUI for the iPhone app experience.
- PhotoKit for user-granted Photos library access.
- Vision, OCR, and barcode-style local analysis where applicable.
- UserNotifications for local reminders.
- StoreKit 2 for the one-time Pro unlock.
- App Intents for navigation-only Shortcuts support.
- Foundation Models framework and Apple Intelligence where available.
- Local persistence using project-appropriate on-device storage, including UserDefaults for lightweight local state.
- XCTest and Xcode simulator testing.

## Architecture Summary

Expired uses a local-only scanner pipeline. The public-safe shape is:

```mermaid
flowchart LR
    A[User Photos Library] --> B[PhotoKit permission and read access]
    B --> C[Local scanner signals]
    C --> D[Standard suggestions]
    D --> E[Optional Smart Suggestions layer]
    E --> F[Tracking and expiration]
    F --> G[Review-first deletion]
```

Important boundaries:

- Local-only processing.
- Fallback-first Smart Suggestions.
- No cloud backend.
- No account system.
- No photo upload.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the public-safe architecture notes.

## Privacy-First Design

Expired treats the Photos library as private user data. The app asks for Photos access through the system permission model, analyzes candidates on device, and keeps cleanup decisions user-led.

- Photos are not uploaded.
- No account is required.
- Deletion is review-first and requires user confirmation.
- iOS Photos confirmation may appear before deletion.
- Smart Suggestions are bounded by local signals and availability checks.
- App Intents are navigation-only and do not scan, upload, purchase, or delete.

See [docs/PRIVACY_AND_SAFETY.md](docs/PRIVACY_AND_SAFETY.md).

## Apple Intelligence And Smart Suggestions

Where available, Expired can add Smart Suggestions using Apple Intelligence and the Foundation Models framework. The standard scanner remains the fallback and baseline. Smart Suggestions are designed as an optional enrichment layer, not a cloud AI upload path.

The current product model is:

- Free standard cleanup.
- 7-day Smart Trial for Smart Suggestions.
- One-time Pro unlock.
- No subscription.

## App Intents And Shortcuts

Expired supports App Intents as navigation-only shortcuts. They can take the user to relevant in-app surfaces, but they do not perform background scanning, delete photos, start purchases, upload content, or bypass review.

## Testing And QA

The private app uses XCTest, UI tests, simulator screenshot automation, configuration checks, and manual QA checklists. This public mirror includes only documentation and simulator/demo-safe assets. It does not include production source, Xcode projects, StoreKit configuration, signing material, or private test fixtures.

## Project Status

Expired is in active private development. This public mirror is prepared for portfolio, conference, and demo review. It should not be interpreted as an open-source release or a completed App Store submission.

## Roadmap

- Continue manual QA on real devices and simulator edge cases.
- Validate TestFlight readiness before external distribution.
- Finalize App Store metadata, support, and privacy materials.
- Expand public-safe demo material as the private product stabilizes.
- Explore additional local-only review flows for temporary photo cleanup.

See [docs/ROADMAP.md](docs/ROADMAP.md).

## Repository Contents

This package intentionally contains documentation and media only:

```text
PublicMirror/
  README.md
  NOTICE.md
  assets/
    logo-expired.png
    screenshots/
  docs/
    ARCHITECTURE.md
    PRIVACY_AND_SAFETY.md
    TECH_STACK.md
    ROADMAP.md
    PUBLICATION_CHECKLIST.md
```

The production app source code remains private and proprietary.

## Author

Created by Alejandro Sanchez Guinea.

Contact: [add portfolio URL or email before publishing]
