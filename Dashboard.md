# Dashboard Overview

The dashboard is the MyGarage home page. It shows a grid of vehicle cards — one per vehicle — with sort and filter controls and an **Add Vehicle** button.

---

## Vehicle Cards

Each vehicle is a card; click it to open the full vehicle page.

- **Photo** with year / make / model and the VIN below it
- **Maintenance badge** — count of overdue or upcoming reminders (red when overdue)
- **Shared badge** — on vehicles shared with you, with a tooltip showing who shared it and whether you have view or edit access
- **ARCHIVED watermark** — on archived vehicles
- **Counts** — service records, fuel fill-ups, maintenance items, and documents
- **Recent activity** — last service date, last fill-up date, and latest odometer
- **Fuel economy** — your all-time average, plus recent economy (the average of your last 3 fill-ups)
- **Live telemetry** — a compact LiveLink panel when the vehicle has a linked WiCAN device
- **View Details** button

Distances and fuel economy are shown in your own units, set under **Settings → System → Units**. Each quantity is chosen separately, so miles with litres is a valid combination. See [Units](Units).

---

## Search and Notifications

Two controls live in the top bar on every page:

- **Search** — find a vehicle or a reminder by name from anywhere in the app
- **Notification bell** — an inbox of overdue and upcoming reminders across all
  your vehicles. Dismissing an item hides it from the inbox; it does **not**
  complete the reminder, which stays due on the vehicle. Dismissals are stored
  in the browser, so they don't follow you to another device.

---

## Sorting and Filtering

Controls above the grid:

- **Sort**: Sort by Name, Newest First, Oldest First, By Maintenance (most overdue/upcoming first)
- **Filter** (appears only when vehicles are shared with you): All Vehicles, My Vehicles, Shared With Me
- **Select** — pick several vehicles at once to archive them in one action

---

## Archived Vehicles

Archived vehicles show an **ARCHIVED** watermark. Turning off a vehicle's visibility ("Hide from garage") removes it from the dashboard and the [widget API](Homepage-Integration) entirely. Manage archiving from the vehicle page or Settings.

---

## Adding a Vehicle

Click **Add Vehicle** (top right) to open the vehicle wizard.

---

## Mobile

The grid collapses to one card per row on small screens. On a phone, signing in redirects to a streamlined **Quick Entry** page for fast fuel, service, and mileage logging; toggle it in **Settings → Mobile Experience**.

---

## Multi-User

With **local** or **OIDC** authentication, each user sees the vehicles they own plus any shared with them. Shared vehicles carry a **Shared** badge and enable the ownership filter above the grid. Family and multi-user management live under **Settings** — see [Family Multi-User](Family-Multi-User).

---

## Need Help?

- **Troubleshooting** - See [Troubleshooting Guide](Troubleshooting)
- **FAQ** - Common questions at [FAQ](FAQ)
- **Community** - [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions)

---

**Next**: Learn about [Managing Vehicles](Managing-Vehicles) or explore [Service Visits](Service-Records).
