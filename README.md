![HomeBeacon app icon](docs/images/app-icon.png)

# HomeBeacon

**Your home. Your responsibilities. All in one place.**  
A smart home manager for iPhone and iPad: bills, maintenance, safety checks, appliances, energy deals, and budgeting.

![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20iPadOS%2018%2B-blue)
![Swift](https://img.shields.io/badge/Swift-5-orange)
![UI](https://img.shields.io/badge/UI-SwiftUI-informational)
![Data](https://img.shields.io/badge/data-SwiftData%2C%20on--device-success)

---

## Documentation

| Document | What's in it |
| :--- | :--- |
| [User Guide](docs/USER_GUIDE.md) | How to use every feature, step by step, plus troubleshooting and FAQ |
| [Privacy Policy](docs/PRIVACY.md) | What data the app handles, what leaves the device, and your rights under UK GDPR |

## About

Homeowners, tenants, and landlords often juggle bill dates, repairs, safety certificates, and appliance paperwork across spreadsheets, apps, and paper files. HomeBeacon brings them together in one place and reminds you before anything is due, so you can prevent expensive repairs and plan household spending.

**Who it's for:** Homeowners, tenants, landlords and property managers, families sharing household jobs, and first-time buyers.

## Features

| Feature | What it does |
| :--- | :--- |
| **Home dashboard** | Home health score, key totals, overdue items, a 30-day agenda with one-tap Paid / Done buttons, and a spending snapshot |
| **Bill tracker** | Recurring bills with due dates, Direct Debit flags, payment history, and reminders. Recording a payment rolls the due date forward automatically |
| **Energy Deal Check** | True yearly energy cost compared with the Ofgem price cap, alerts for the 49-day penalty-free switching window, and live Octopus Energy tariffs for the user's region |
| **Maintenance** | Jobs by room and priority, with estimated and actual costs, contractors, linked appliances, and repeating jobs |
| **Smart reminders** | 22 UK templates (gas safety CP12, EICR, EPC, boiler service, smoke and CO alarms, legionella, and more) plus custom reminders, all as local notifications |
| **Appliances** | Photos, model and serial numbers, warranty status, PDF manuals and receipts (Quick Look), support numbers, and service history |
| **Budget planner** | Monthly plan vs. actual by category, "true monthly cost" of the home, 6-month history, 12-month forecast (Swift Charts), and savings funds |
| **Multiple properties** | Switch between homes, rentals, and let properties, or view them all together |

The app adapts to the device: **iPad** uses a sidebar with every section; **iPhone** uses five tabs (`Home`, `Bills`, `Upkeep`, `Appliances`, `Budget`), with Maintenance and Smart Reminders sharing the `Upkeep` tab.

## Privacy at a glance

* All data is stored **on the device** with SwiftData. There are no accounts, servers, analytics, ads, or tracking.
* The only network call is the optional **Octopus Energy public API** (`api.octopus.energy`) for postcode-to-region lookup and tariff prices. Usage, rates, and supplier details never leave the device.
* Reminders are **local notifications** scheduled on the device.

Full details: [Privacy Policy](docs/PRIVACY.md).

## Getting started

### Requirements

* Xcode 16 or later
* iOS / iPadOS 18 SDK
* No third-party dependencies

### Build and run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/HomeBeacon.git
   cd HomeBeacon
   ```
2. Open `HomeBeacon.xcodeproj`.
3. Select the **HomeBeacon** target → **Signing & Capabilities**, choose your team, and change the bundle identifier from `com.yourcompany.homebeacon`.
4. Pick an iPhone or iPad simulator and press `⌘R`.

On first launch, the app loads a sample household (a home and a let flat) so every screen has data. Clear it in **Settings → Erase all data**.

> **Tip:** Prefer [XcodeGen](https://github.com/yonaskolb/XcodeGen)? A `project.yml` is included—just run `xcodegen generate`.

## Project structure

```text
HomeBeacon/
├── HomeBeacon.xcodeproj          Xcode 16 project (folder-synchronised)
├── project.yml                   XcodeGen spec (optional)
├── docs/
│   ├── USER_GUIDE.md             End-user guide
│   ├── PRIVACY.md                Privacy policy
│   └── images/                   README assets
└── HomeBeacon/
    ├── App/                      App entry point and ModelContainer
    ├── Models/                   SwiftData models, enums, energy plan
    ├── Services/                 Notifications, agenda, budget maths, reminder templates,
    │                             energy reference data, quote providers, sample data, theme
    ├── Views/                    Dashboard, Bills, Energy, Maintenance, Reminders,
    │                             Appliances, Budget, Settings, shared components
    └── Assets.xcassets           App icon (default, dark, tinted) and accent colour
```

## Architecture

* **SwiftUI + SwiftData**, Swift 5 language mode, iOS 18 deployment target.
* **Apple frameworks only:** Swift Charts, PhotosUI, QuickLook, UserNotifications, UniformTypeIdentifiers.
* **CloudKit-ready models:** Every attribute has a default and every relationship is optional. To enable iCloud sync or family sharing, add the iCloud (CloudKit) capability and pass `cloudKitDatabase: .automatic` to the `ModelConfiguration` in `HomeBeaconApp.swift`.
* Enums are stored as raw strings for safe schema evolution.
* `NotificationManager` rebuilds all pending reminders on launch, so they stay correct after edits, restores, and time-zone changes.

## Maintaining the Energy Deal Check

* **Price cap data** is in `Services/EnergyReference.swift` and currently holds Ofgem's 1 October – 31 December 2026 Direct Debit GB-average rates. Ofgem updates the cap every three months (next announcements: 25 Nov 2026, 23 Feb 2027, 26 May 2027). Update the file each quarter or move it to remote config. The app warns users if the figures go out of date.
* **Live tariffs** come from the free Octopus Energy public API (no key needed). The UI labels these as single-supplier results, never as the whole market.
* **Whole-market comparison:** `PartnerQuoteProvider` in `Services/EnergyQuoteProviders.swift` is the slot for an Ofgem-accredited comparison partner (for example, the Uswitch Energy Partners API or Switchcraft Energy API). Add `EnergyPartnerBaseURL` and `EnergyPartnerAPIKey` (ideally served from a backend, never committed to this repo) and implement `quotes(for:)`. Until then, users see "Coming soon".

## Roadmap

* [ ] Whole-market energy comparison and switching through a comparison partner
* [ ] StoreKit 2 subscriptions (Free, HomeBeacon Plus, Landlord Pro)
* [ ] iCloud sync and family sharing (`CKShare`)
* [ ] Home Screen widgets for upcoming bills and checks
* [ ] Receipt and manual scanning with VisionKit
* [ ] Export my data (CSV / PDF), including reports for landlords' accountants
* [ ] Trusted tradespeople directory

## Contact

**Adnan Altimeemy** — Independent developer, Manchester, UK  
Email: [adnanaltimeemy@gmail.com](mailto:adnanaltimeemy@gmail.com)

Found a bug or have an idea? Open an [issue](../../issues).

## Licence

Copyright © 2026 Adnan Altimeemy. All rights reserved.