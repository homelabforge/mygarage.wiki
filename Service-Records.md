# Service Visits

Complete guide to tracking vehicle maintenance, repairs, and service history in MyGarage.

---

## Why Track Service?

- **Maintenance Reminders** - Never miss oil changes or inspections
- **Resale Value** - Documented service history increases vehicle value
- **Warranty Claims** - Proof of regular maintenance for warranty coverage
- **Tax Deductions** - Business vehicle expense tracking
- **Pattern Recognition** - Identify recurring issues or excessive repairs
- **Cost Analysis** - Understand true cost of ownership

---

## Service Visits Overview

MyGarage uses a **Service Visit** model that mirrors real-world shop invoices:

- **Service Visit** - A single trip to a shop (or DIY session)
- **Line Items** - Individual services, parts, and labor within a visit
- **Tax & Fees** - Separate tracking for tax, shop supplies, and misc fees
- **Vendors** - Track where you get work done

### Example Service Visit

```
Date: 2026-01-15
Vendor: Jiffy Lube #1234
Mileage: 45,000

Line Items:
  1. Oil Change (Routine) - $45.99
  2. Air Filter Replacement (Routine) - $24.99
  3. Cabin Air Filter (Routine) - $34.99

Subtotal: $105.97
Tax: $8.48
Shop Supplies: $3.50
Total: $117.95
```

---

## Adding a Service Visit

### Quick Add

1. From dashboard, click vehicle card → **"Add Service"**
2. Fill in basic info:
   - **Date** - When service was performed
   - **Odometer** - Current mileage
   - **Vendor** - Where service was done (or "DIY")
3. Add line items:
   - Click **"Add Line Item"**
   - Enter description, category, cost
   - Repeat for each service performed
4. Add tax and fees (optional):
   - Tax Amount
   - Shop Supplies
   - Miscellaneous Fees
5. Click **"Save"**

### Creating a Follow-up Reminder

While adding a visit you can create a **Reminder** for the next service (by date, mileage, or both) so it appears on the calendar and dashboard. See [Reminders](#reminders) below.

---

## Line Items

Each service visit contains one or more line items representing individual services.

### Line Item Fields

- **Description** - What was done (e.g., "Replace brake pads")
- **Category** - Service category (Routine, Repair, Inspection, etc.)
- **Service Type** - Specific service type (Oil Change, Brake Repair, etc.)
- **Cost** - Amount for this line item
- **Notes** - Additional details (part numbers, specifications)

### Service Categories

**Routine Maintenance**
- Oil Change, Tire Rotation, Air Filter, Fluid Top-Off, Wiper Blades

**Scheduled Services**
- Inspection, Emissions Test, Tune-Up, Transmission Service, Coolant Flush

**Repairs**
- Brake Repair, Engine Repair, Transmission Repair, Electrical, HVAC, Suspension

**Tires & Wheels**
- Tire Replacement, Alignment, Balancing, Flat Repair

**Detailing**
- Car Wash, Wax, Ceramic Coating, Paint Correction, Interior/Exterior Detailing

**Upgrades**
- Performance, Audio/Electronics, Lighting, Window Tinting

---

## Vendors

Track where you get service done:

### Vendor Types

- **Shop** - Commercial repair shops, dealerships, chain stores
- **Dealer** - Factory-authorized dealerships
- **Self** - DIY maintenance at home
- **Other** - Mobile mechanics, friends, specialty shops

### Vendor Information

- Name (e.g., "Jiffy Lube #1234")
- Address
- Phone
- Website
- Notes

### Vendor History

MyGarage tracks per vendor:
- Number of service visits
- Total amount spent
- Last visit date

This helps identify your most-used shops and spending patterns.

---

## Tax & Fees

Real-world invoices include more than just parts and labor. MyGarage tracks:

### Tax Amount
Sales tax on parts and labor.

### Shop Supplies
Environmental fees, shop materials, disposal charges.

### Miscellaneous Fees
Other fees (hazmat disposal, diagnostic fees, etc.)

### Cost Calculation

- **Subtotal** = Sum of all line item costs
- **Total** = Subtotal + Tax + Shop Supplies + Misc Fees

Both values display in the service visit list:
- Collapsed view shows **Total** (matches your receipt)
- Expanded view shows full **Cost Breakdown**

---

## Attachments

Attach receipts, invoices, and photos to service visits.

### Supported Formats
- **Documents**: PDF
- **Images**: JPG, PNG

### Uploading Attachments

1. Create or edit a service visit
2. Scroll to **Attachments** section
3. Click **"Upload"** or drag files
4. Files are associated with the visit

### Viewing Attachments

- Thumbnail previews appear under "Services Performed"
- Click thumbnail to open in new browser tab
- Download original files from attachment list

---

## Reminders

Proactive maintenance is tracked with **Reminders**. Reminders live under the
vehicle's **Tracking → Reminders** sub-tab and drive the calendar and dashboard.

Since v3.5.0 a reminder can repeat. The model has three parts:

- A **maintenance rule** says how often something is due: a distance, a number
  of months, or engine hours, on one vehicle. Rules come from a reminder pack,
  from the reminder form (switch on **Repeat this maintenance**), or from a
  service line item (**Repeat after this service**).
- A **service record** says when the work was actually done.
- The **reminder** is what is due next, counted from the most recent matching
  service: its date and its odometer or hours reading, never the vehicle's
  latest reading. A rule of 7,500 mi or 6 months after an oil change on
  June 13 at 88,896 mi is due at 96,396 mi **or** on December 13, whichever
  comes first. The projected date you reach the mileage at your current driving
  rate is shown separately and moves as you drive; the calendar threshold does
  not.

### Completing a reminder

**Mark done** asks for the completion date and reading and records the work as
a new service visit (default), links an existing visit, or just closes the
reminder. A repeating reminder's next cycle is created from what you enter.

Logging a service visit works the other way round too: a line item whose
maintenance type matches an active rule completes that rule's pending reminder
and creates the next one.

### Snoozing a reminder

Something due that you cannot get to yet can be snoozed from the reminder's
clock button: **1 week**, **1 month**, or a date you pick. While a reminder is
snoozed it is hidden from the overdue and upcoming counts, the notification
inbox and scheduled notifications, and the row shows **Snoozed until** that
date.

Snoozing changes nothing about when the work is actually due. The due date and
the mileage target stay exactly as they were, the reminder still appears in the
list and on the calendar, and on the chosen date it comes back with its real
status - so a reminder that was overdue returns overdue. **Unsnooze** clears it
early, and completing the reminder clears it too.

### Maintenance types

Every service line item and reminder carries a maintenance type (engine oil and
filter, tire rotation, brake fluid, and so on). MyGarage classifies a
description when you leave the type blank, but only when it is sure: "Oil
Change" and "Oil & Filter Change" are the same type, "Tire Replacement" is not
a tire rotation, and "Rotate and replace tires" is left for you to type. Pick
the type on the line item when the description is ambiguous.

### Reminder Packs

A pack is a set of maintenance rules you can apply in one click. MyGarage
ships a catalog of them: oil and filter, tire rotation, seasonal ATV and UTV
service, snowmobile pre-season, boat winterization, and so on. The list
filters itself by vehicle type.

Applying a pack shows a preview first. Each item reports the rule it creates
or reuses, the service it will count from ("Existing maintenance history
found"), and any reminder of the same type it adopts instead of duplicating.
You can point an item at a service the classifier left untyped, or treat the
work as done today, before you apply. Applying the same pack twice changes
nothing.

#### Changing an interval as you apply

Any interval in the preview can be typed over before you apply: a pack that
says 5,000 miles becomes 7,500 on this vehicle if that is what you run. The
preview re-reads as you type, so the due date and odometer you see are the
ones you will get.

An interval you type is YOUR instruction and wins, including over a rule the
vehicle already has. That is the one exception to the line below: left alone,
a pack never overwrites intervals you have already tuned on a vehicle.

#### Saving your own pack

Since v3.6.0 you can save a vehicle's own recurring reminders as a named pack
and apply it to your other vehicles. Get one vehicle's schedule right with the
tools you already use, then open its **Tracking → Reminders** sub-tab and
choose **Save as pack**.

There is no separate pack editor, by design: the vehicle IS the editor. To
change a saved pack, adjust the vehicle and save over the pack again.

The dialog lists that vehicle's repeating reminders with everything ticked.
Untick anything you do not want to carry over, name the pack, and choose which
vehicle types it suits. Leave them all unticked to offer it on every vehicle.

Two kinds of reminder cannot go in a pack, and both are shown greyed out with
the reason rather than quietly dropped:

- one with **no maintenance type**, because a pack finds its rule by type and
  a typeless reminder would come back typed and start matching services it
  should not, and
- the **second reminder of a type you have already ticked**, because both
  would resolve to the same rule and one would vanish.

Saved packs appear in the same list as the shipped ones, marked as saved, and
are visible to everyone who uses your MyGarage. The person who saved a pack,
and any admin, can rename it, delete it, or save a vehicle over it. A pack
saved before you turned authentication on has no owner recorded, so only an
admin can change it.

Renaming a pack keeps its identity, so reminders already created from it stay
linked to it.

### Duplicates

Installations upgraded from earlier versions may hold two pending reminders
for one maintenance item (one from a pack, one linked to a service). They are
flagged as possible duplicates with a **Review** action: keep one, and the
others are marked superseded, never deleted.

---

## Service History View

### Default View

Services display as collapsible cards:
- Most recent at top
- Shows date, vendor, total cost
- Click to expand for full details

### Expanded View Shows

- All line items with descriptions
- Cost breakdown (subtotal, tax, fees, total)
- Attached files (thumbnails)
- Notes and mileage

---

## Filtering Service History

### Quick Filters

- **All Services** - Show everything
- **This Year** - Current calendar year
- **By Category** - Filter by service category

### Search

Search across:
- Vendor names
- Line item descriptions
- Notes

---

## Editing Service Visits

1. Go to vehicle → **Service History**
2. Click visit to expand
3. Click **"Edit"** button
4. Modify any fields:
   - Add/remove line items
   - Update costs
   - Change vendor
   - Add attachments
5. Click **"Save"**

---

## Deleting Service Visits

**Warning: Deletion is permanent!**

1. Click visit to expand
2. Click **"Delete"**
3. Confirm deletion
4. Visit and all attachments are removed

---

## Best Practices

### Be Consistent

- Always record odometer reading
- Enter all line items from your receipt
- Include tax and fees for accurate totals
- Attach receipts for major services

### Use Detailed Descriptions

**Basic**: "Oil change"
**Better**: "Oil change - Mobil 1 Extended Performance 5W-30 (6 quarts), Fram Ultra XG10575 filter"

### Set Up Reminders

Create reminders for:
- Oil changes (every 5,000 mi / 6 months)
- Tire rotations (every 7,500 mi)
- Inspections (annual)
- Fluid flushes (per manufacturer schedule)

### Track Vendors

Create vendor entries for:
- Your regular shop
- Dealership service department
- Tire shop
- Oil change locations
- "DIY" for home maintenance

---

## Exporting Service History

### For Tax Purposes

1. Go to **Service History**
2. Filter by date range (e.g., "2025 Tax Year")
3. Export as CSV or PDF
4. Provide to accountant

### For Vehicle Sale

1. Export complete service history
2. Include as PDF with vehicle listing
3. Documented maintenance increases resale value

### For Warranty Claims

1. Export services within warranty period
2. Include attached receipts
3. Submit to manufacturer/dealer

---

## Need Help?

- **Attachment Issues** - See [Troubleshooting Guide](Troubleshooting)
- **Reminder Problems** - See [FAQ](FAQ)
- **Community** - [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions)

---

**Next**: Explore [Fuel Tracking](Fuel-Tracking) or learn about [Document Management](Documents).
