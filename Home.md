# MyGarage Wiki

Welcome to the MyGarage documentation! MyGarage is a self-hosted vehicle maintenance tracker that helps you manage your vehicles, track maintenance history, monitor fuel economy, and store important documents—all without sending your data to third-party cloud services.

## What is MyGarage?

MyGarage is a comprehensive vehicle maintenance tracking application designed for homelab enthusiasts and anyone who values privacy and data ownership. Built with modern web technologies (Python 3.14 + FastAPI backend, React 19 + Bun 1.4.2 frontend), it combines powerful features with ease of deployment.

### Key Features

- **VIN Decoding** - Automatically pull vehicle details from the NHTSA database
- **Service Visits** - Track maintenance with line items, tax/fees, and attachments
- **Reminders** - Date, mileage, hours or smart maintenance reminders that can repeat after each service, with due alerts and snooze
- **LiveLink Telemetry** - Real-time OBD2 data, drive sessions, and DTCs via a WiCAN device or the Torque Pro app, plus MQTT sensors such as Mopeka propane tank levels
- **POI Finder** - Discover nearby auto and RV shops, EV charging, gas stations, and propane
- **Fuel & DEF Tracking** - Log fill-ups (and DEF for diesels) and analyze fuel economy trends
- **EV Charge Sessions** - Charge level, start and end state of charge, and battery health
- **Engine Hours Tracking** - Hour meters for ATVs, equipment, and generators, with hours-based reminders
- **Tires** - Tread, DOT and pressure tracking with reading history, mount periods, rotation and sets, wear projection and low-tread reminders
- **Brakes** - Pad, shoe, rotor and drum measurements per corner, disc or drum per axle, brake jobs, wear estimates and low-brake reminders
- **Parts & Supplies** - Track fluids, filters and parts on hand; their cost folds into service visits
- **Insurance** - Household policies that cover several vehicles, with a standard coverage sheet per vehicle, per-vehicle shares, renewals and history
- **Analytics** - Cost trends, rolling averages, projections, and PDF reports
- **Document Management** - Store registration, insurance papers and manuals
- **Tolls & Financing** - Toll tags and transactions, and lease, loan and fee payments
- **Notifications** - ntfy, Gotify, Pushover, Slack, Discord, Telegram, Matrix, or email
- **Inbound Webhooks** - Log fuel, odometer readings, and completed reminders from scripts or automations
- **Multi-Vehicle Support** - Cars, trucks, SUVs, motorcycles, ATVs, UTVs, snowmobiles, boats, bicycles and e-bikes, RVs, fifth wheels, travel trailers, trailers, and electric or hybrid vehicles
- **Family Multi-User System** - Vehicle sharing, transfers, and family dashboard
- **Languages & Currencies** - English, German, French, Italian, Malay, Polish, Brazilian Portuguese, Russian, Ukrainian; 17 currencies
- **Units** - Imperial, metric, or a custom set with a separate unit for each of eleven quantities; each vehicle can also read its odometer in km or mi
- **Self-Hosted** - Your data stays on your infrastructure

## Getting Started

📘 **New User?** Start with our [Quick Start Guide](Quick-Start)

📦 **Installation Help?** See our [Installation Guide](Installation)

🚗 **First Time Setup?** Follow our [First Time Setup Tutorial](First-Time-Setup)

## User Guides

- [Dashboard Overview](Dashboard) - Understanding your garage at a glance
- [Managing Vehicles](Managing-Vehicles) - Adding and editing vehicles
- [Service Visits](Service-Records) - Tracking maintenance history
- [Parts & Supplies](Supplies) - Fluids, filters and parts on hand, and their real cost
- [Insurance](Insurance) - One policy covering many vehicles, standard coverages, renewals, switching insurers, and policy history
- [Tolls & Financing](Tolls-And-Financing) - Toll tags and transactions, and financing payments
- [POI Finder](POI-Finder) - Discover nearby shops, EV charging, gas stations, and propane
- [Fuel Tracking](Fuel-Tracking) - Monitoring fuel economy
- [Engine Hours Tracking](Engine-Hours-Tracking) - Hour-metered equipment, ATVs, and generators
- [Tires](Tires) - Tread and pressure readings, mount history, rotation and sets, wear projection, and low-tread reminders
- [Brakes](Brakes) - Pad and rotor (or shoe and drum) measurements per corner, brake jobs, wear estimates, and low-brake reminders
- [Analytics](Analytics) - Cost trends, projections, and reports
- [LiveLink](LiveLink) - Real-time OBD2 telemetry with WiCAN or Torque Pro, plus GPS trips, MQTT sensors and propane tanks
- [Fifth Wheels & RVs](Fifth-Wheels-And-RVs) - Specialized tracking for recreational vehicles
- [Documents](Documents) - Storing and organizing vehicle documents
- [Family Multi-User](Family-Multi-User) - Vehicle sharing, transfers, and family dashboard
- [Language & Translations](Language-And-Translations) - Switching languages and contributing translations
- [Units](Units) - Imperial, metric, or per-quantity custom units
- [Country & Europe](Country-And-Europe) - Country profiles, inspection reminders, EU registration certificate import, European VINs and recalls

## Configuration

- [Authentication](Authentication) - Setting up user accounts and SSO
- [Database Configuration](Database-Configuration) - SQLite vs PostgreSQL
- [Reverse Proxy](Reverse-Proxy) - Traefik, Nginx, and Caddy setup
- [Homepage Integration](Homepage-Integration) - Widget API keys for gethomepage-style dashboards
- [Inbound Webhooks](Webhooks) - Logging fuel, odometer, and reminders from scripts or automations, plus Telegram fuel commands

## Help & Support

- [FAQ](FAQ) - Frequently asked questions
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [GitHub Issues](https://github.com/homelabforge/mygarage/issues) - Report bugs or request features
- [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions) - Community support
- [Discord](https://discord.gg/YG2vV32NBg) - Join the HomelabForge community

## Resources

- **GitHub Repository**: [homelabforge/mygarage](https://github.com/homelabforge/mygarage)
- **README**: [Main documentation](https://github.com/homelabforge/mygarage/blob/main/README.md)
- **Security Policy**: [SECURITY.md](https://github.com/homelabforge/mygarage/blob/main/SECURITY.md)
- **Contributing**: [CONTRIBUTING.md](https://github.com/homelabforge/mygarage/blob/main/CONTRIBUTING.md)
- **Website**: [homelabforge.io/builds/mygarage](https://homelabforge.io/builds/mygarage/)

---

*MyGarage is open source software released under the MIT License.*
