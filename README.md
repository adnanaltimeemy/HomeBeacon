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
| [Support.md] | Adds SUPPORT.md with contact details, what to include when asking for help, answers to common questions (notifications, moving to a new phone, deleting data, cost) and links to the User Guide and Privacy Policy.
 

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



## Contact

**Adnan Altimeemy** — Independent developer, Manchester, UK  
Email: [adnanaltimeemy@gmail.com](mailto:adnanaltimeemy@gmail.com)

Found a bug or have an idea? Open an [issue](../../issues).

## Licence

Copyright © 2026 Adnan Altimeemy. All rights reserved.
