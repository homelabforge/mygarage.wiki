# Dashboard Overview

The MyGarage dashboard is your central hub for monitoring all vehicles, viewing recent activity, and accessing quick actions.

---

## Dashboard Layout

The dashboard consists of three main sections:

1. **Statistics Bar** (top) - High-level metrics across all vehicles
2. **Vehicle Cards** (center) - Individual vehicle status and quick actions
3. **Recent Activity** (bottom) - Timeline of recent events

---

## Statistics Bar

Located at the top of the dashboard, this section displays aggregate metrics:

### Total Vehicles
- Count of all vehicles in your garage
- Click to view full vehicle list

### Total Service Visits
- Sum of all service visits across all vehicles
- Includes oil changes, repairs, inspections, tire rotations, etc.
- Click to view all service history

### Total Spent (All Time)
- Combined cost of all services and fuel purchases
- Displayed in your configured currency (default: USD)
- Useful for budgeting and tax purposes

### Average Fuel Economy
- Garage-wide MPG average (if tracking fuel)
- Only vehicles with 2+ fill-ups contribute to this metric
- Updates automatically with each new fuel entry

### Upcoming Reminders
- Count of service reminders due in the next 30 days
- Red badge indicates overdue reminders
- Click to view reminder details

---

## Vehicle Cards

Each vehicle is displayed as a card with key information:

### Card Header

- **Vehicle Photo** - Main image (click to view full size)
- **Nickname/Name** - Display name (e.g., "Daily Driver", "2020 Honda Civic")
- **Year, Make, Model** - Vehicle identification
- **License Plate** - If entered

### Status Indicators

**Last Service**:
- Shows days since last maintenance
- Green: Serviced within 30 days
- Yellow: 30-90 days since last service
- Red: 90+ days since last service

**Odometer**:
- Current mileage reading
- Based on most recent service or fuel entry

**Fuel Economy** (if tracking):
- Recent MPG average (last 5 fill-ups)
- Trend indicator (↑ improving, ↓ declining, → stable)

**Next Reminder**:
- Displays soonest upcoming service reminder
- Shows days until due or miles remaining
- Red text if overdue

### Quick Actions

Each vehicle card includes quick action buttons:

- **Add Service** - Record new maintenance
- **Add Fuel** - Log a fill-up
- **View Details** - Open full vehicle page
- **Edit Vehicle** - Modify vehicle information

### Card Sorting and Filtering

**Sort** vehicle cards by:
- **Name** (alphabetical)
- **Newest First** (by model year)
- **Oldest First** (by model year)
- **By Reminders** (most overdue/upcoming first)

**Filter** by ownership (if you have shared vehicles):
- **All Vehicles** - Show everything
- **My Vehicles** - Only vehicles you own
- **Shared With Me** - Only vehicles shared by others

Change sort and filter options via the dropdown menus above vehicle cards.

---

## Recent Activity Timeline

Located at the bottom of the dashboard, this section shows a chronological timeline of events:

### Event Types

**Service Visits** (🔧):
- Date, vehicle, vendor, service types
- Total cost and odometer reading
- Click to view full visit details

**Fuel Fill-Ups** (⛽):
- Date, vehicle, gallons, cost
- MPG calculated (if previous fill-up exists)
- Click to view fuel history

**Reminders** (🔔):
- Upcoming or overdue service reminders
- Days/miles until due
- Click to view reminder details

**Document Uploads** (📄):
- New registration, insurance, or other documents
- Click to view/download document

### Timeline Filters

Filter recent activity by:
- **All Events** - Show everything
- **Services Only** - Maintenance records only
- **Fuel Only** - Fill-ups only
- **Reminders Only** - Upcoming/overdue reminders
- **By Vehicle** - Filter by specific vehicle

### Timeline Time Range

Adjust how far back the timeline displays:
- **Last 7 Days** (default)
- **Last 30 Days**
- **Last 90 Days**
- **Last Year**
- **All Time**

---

## Search and Filters

### Global Search

Use the search bar (top-right) to find:
- Vehicle names/nicknames
- Service descriptions
- Document text (via OCR)
- Shop/mechanic names
- Part numbers or notes

### Filter Panel

Open the filter panel (left sidebar) to refine dashboard view:

**By Vehicle**:
- Select one or more vehicles to display

**By Date Range**:
- Custom date range for recent activity

**By Service Type**:
- Oil Change, Tire Rotation, Inspection, etc.

**By Cost Range**:
- Filter services by price range

---

## Dashboard Customization

### Dark Mode

Toggle dark mode via Settings menu (top-right):
- **Auto** - Follow system preference
- **Light** - Always light theme
- **Dark** - Always dark theme

### Dashboard Widgets

Enable/disable dashboard widgets in Settings:
- [ ] Show statistics bar
- [ ] Show recent activity timeline
- [ ] Show upcoming reminders
- [ ] Show fuel economy charts

### Default View

Set your preferred default dashboard view:
- **Grid View** - Vehicle cards in grid layout (default)
- **List View** - Compact list with all vehicles
- **Calendar View** - Service and reminder calendar

---

## Quick Add Button

The **floating action button** (bottom-right, + icon) provides quick access to:
- Add Vehicle
- Add Service Visit
- Add Fuel Entry
- Add Reminder
- Upload Document

Available from any page, not just the dashboard.

---

## Mobile Dashboard View

On mobile devices, the dashboard adapts:
- Statistics bar stacks vertically
- Vehicle cards display one per row
- Recent activity shows condensed timeline
- Quick actions accessible via swipe gestures

---

## Multi-User Dashboards

If using **local authentication** or **OIDC** mode:

- Each user sees their own dashboard
- Admin users can view all vehicles
- Standard users only see owned and shared vehicles
- Shared vehicles display a blue **"Shared"** badge with tooltip showing who shared and permission level

### Shared Vehicle Filter

When you have vehicles shared with you, a filter dropdown appears:
- **All Vehicles** - Show both owned and shared
- **My Vehicles** - Show only vehicles you own
- **Shared With Me** - Show only vehicles shared by others

### Family Dashboard (Admin)

Admins can access the **Family Dashboard** for a unified view of all family members' vehicles:
- Navigate to **Family** in the menu
- See all members with their vehicles and reminder counts
- Manage which members appear on the dashboard

See [Family Multi-User](Family-Multi-User.md) for complete details.

Configure user access in **Settings → Users** (admin only).

---

## Export Dashboard Summary

Generate a dashboard summary report:

1. Click **"Export"** button (top-right)
2. Select export format:
   - **PDF** - Visual summary with charts
   - **CSV** - Raw data for spreadsheets
   - **JSON** - Complete data export
3. Choose date range
4. Click **"Download"**

Useful for:
- Tax records
- Insurance documentation
- Vehicle sale records
- Annual maintenance review

---

## Dashboard Performance Tips

For optimal dashboard performance:

- **Limit Recent Activity** - Use 7-day view instead of "All Time"
- **Archive Old Vehicles** - Mark sold/inactive vehicles as archived
- **Regular Backups** - Export data monthly to keep database lean
- **Image Optimization** - Use compressed photos (< 2MB per image)

---

## Need Help?

- **Troubleshooting** - See [Troubleshooting Guide](Troubleshooting.md)
- **FAQ** - Common questions at [FAQ](FAQ.md)
- **Community** - [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions)

---

**Next**: Learn about [Managing Vehicles](Managing-Vehicles.md) or explore [Service Visits](Service-Records.md).
