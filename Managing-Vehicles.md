# Managing Vehicles

Complete guide to adding, editing, organizing, and managing vehicles in MyGarage.

---

## Adding Vehicles

MyGarage offers two methods for adding vehicles: **VIN decoding** (automatic) and **manual entry**.

### Method 1: VIN Decoding (Recommended)

The VIN (Vehicle Identification Number) decoder automatically populates vehicle details from the NHTSA database.

**Steps**:

1. Click **"Add Vehicle"** from the dashboard
2. Enter your 17-character VIN
   - **Where to find VIN**:
     - Dashboard (driver's side, visible through windshield)
     - Driver's door jamb sticker
     - Vehicle registration/title
     - Insurance card
3. Click **"Decode VIN"**
4. MyGarage fetches data from NHTSA vPIC API:
   - ✅ Year
   - ✅ Make
   - ✅ Model
   - ✅ Trim/Series
   - ✅ Body Style
   - ✅ Engine Type
   - ✅ Engine Displacement
   - ✅ Cylinders
   - ✅ Transmission
   - ✅ Drive Type (FWD, RWD, AWD)
   - ✅ Fuel Type
   - ✅ GVWR (Gross Vehicle Weight Rating)
5. **Review and edit** decoded data (some fields may be missing)
6. Add optional fields:
   - **Nickname** - "Daily Driver", "Weekend Car", "The Red Rocket"
   - **License Plate** - Current registration
   - **Color** - Exterior color (not always decoded)
   - **Purchase Date** - When you acquired the vehicle
   - **Purchase Price** - Original cost (for depreciation tracking)
   - **Current Odometer** - Current mileage
7. Click **"Save Vehicle"**

**VIN Decoding Notes**:
- Only works for vehicles sold in the United States (NHTSA database)
- Some older vehicles (pre-1981) may not decode properly
- Commercial vehicles, motorcycles, and RVs may have limited data
- Data is pulled in real-time from [NHTSA vPIC API](https://vpic.nhtsa.dot.gov/api/)

### Method 2: Manual Entry

For vehicles that don't decode or international vehicles:

1. Click **"Add Vehicle"**
2. Click **"Enter Manually"** (bottom of form)
3. Fill in required fields:
   - **Year** (e.g., 2020)
   - **Make** (e.g., Honda)
   - **Model** (e.g., Civic)
4. Fill in optional fields:
   - Trim (e.g., EX-L, Sport, Touring)
   - VIN (for reference, even if it doesn't decode)
   - Nickname
   - License Plate
   - Color
   - Engine (e.g., "2.0L Turbo I4")
   - Transmission (e.g., "CVT", "6-Speed Manual")
   - Drive Type (FWD, RWD, AWD, 4WD)
   - Fuel Type - chosen from a fixed list (Gasoline, Diesel, Electric, Hybrid, Plug-in Hybrid, E85, Propane/LPG, CNG, Hydrogen, Other); unknown values are rejected
   - Secondary Fuel Type - optional, for multi-fuel vehicles (plug-in hybrid, flex-fuel, dual-fuel)
   - Purchase Date
   - Purchase Price
   - Current Odometer
5. Click **"Save Vehicle"**

---

## Adding Vehicle Photos

### Primary Photo

1. Go to vehicle detail page
2. Open the **Photos** tab
3. Click **"Upload Photo"** or drag-and-drop
4. **Supported formats**: JPG, PNG, WEBP
5. **Max size**: 10MB
6. **Recommended size**: 1920×1080 or larger
7. MyGarage automatically:
   - Compresses images for web display
   - Generates thumbnails
   - Preserves original for download
8. Click **"Save"**

### Additional Photos

Add multiple photos to showcase your vehicle:

1. Go to vehicle detail page
2. Click **"Photos"** tab
3. Click **"Add Photos"** or drag-and-drop multiple files
4. Organize photos:
   - **Drag to reorder** - First photo becomes primary
   - **Add captions** - "Engine Bay", "Custom Wheels", etc.
   - **Delete photos** - Click trash icon
5. Click **"Save"**

**Photo Best Practices**:
- Use well-lit, high-quality photos
- Include multiple angles (front, rear, sides, interior)
- Capture modifications or custom features
- Update photos after major changes (new paint, body work)

---

## Editing Vehicle Information

**You edit a field by clicking the card that shows it.** Each card on the
vehicle's Overview tab opens a slide-in panel containing just that card's
fields, so you change what you're looking at instead of hunting through one
long form.

| Click this card | To edit |
|-----------------|---------|
| **Basic Information** | Year, make, model, licence plate, exterior/interior colour, assembly location |
| **Vehicle Details** | Trim, body class, drive type, doors, GVWR class, wheel and tire specs |
| **Powertrain** | Displacement, cylinders, engine and transmission description, transmission type/speeds, drivetrain |
| **Warranty** | Warranty coverage details |
| **Pricing** | Purchase and sale dates and prices, plus the MSRP figures |
| **Equipment** | Standard and optional equipment — add and remove items |
| **Fluids & Torque** | Oil viscosity, oil capacity, oil and fuel filter part numbers, lug nut torque, coolant, brake and transmission fluid types, plus free-text notes |

Make your changes and click **Save Changes**.

### Fluids & Torque

Added in v3.3.0. The maintenance numbers you look up in a manual and then forget:
oil viscosity and capacity, oil filter and fuel filter part numbers, lug nut
torque, and coolant, brake and transmission fluid types.

Two things worth knowing:

- **Every value is entered and shown in your own units.** Lug nut torque follows
  your torque unit (Nm or lb-ft). Oil capacity follows your volume unit, with one
  deliberate exception below.
- **Oil capacity is read in quarts wherever fuel is read in gallons.** Nobody
  quotes an engine in gallons. If your volume unit is US gallons you enter
  quarts, and a UK volume unit gets the Imperial quart. A litre reader is
  unaffected. Before v3.3.0 this shared the fuel unit, so entering `12` for a
  twelve-quart engine stored 45.4 litres and the card read `12 gal` straight back
  again, which hid the error completely. **If you entered an oil capacity before
  upgrading, check it.**

The fuel filter field is offered on every vehicle, not only diesels. A diesel's
filters are a scheduled item and an older petrol vehicle's inline filter is a
real service part. Leave it blank and the card omits the row.

These fields also feed **Ask My Garage**, which answers oil and torque questions
from what you have recorded rather than guessing from the year, make and model.

---

### Vehicle Settings

A handful of settings aren't shown on any card. Those live in the
**Vehicle Settings** panel, opened from the button next to the cards:

- Nickname and vehicle type
- Usage tracking (distance, engine hours, or both)
- Fuel type and DEF tracking
- Window sticker upload
- Torque Pro sources

**Note**: Editing core vehicle info (year, make, model) does not affect historical service records - they remain associated with the vehicle.

**Note**: The VIN cannot be changed after a vehicle is created — it's the vehicle's
permanent identifier. Add the vehicle again if you entered the wrong VIN.

---

## Archiving Vehicles

Mark sold or inactive vehicles as archived instead of deleting them:

**Why Archive Instead of Delete?**
- Preserves complete service history
- Useful for tax records and documentation
- Can restore archived vehicles later
- Keeps data for future reference (resale value, maintenance patterns)

**How to Archive**:

1. Go to vehicle detail page
2. Click **"Remove"** (red button in the actions row), then choose **Archive**
3. Select an **Archive Reason** (required): Sold, Totaled, Gifted, Trade-in, or Other
4. Optionally add notes. Sale price and date are offered for **Sold** and **Trade-in** only
5. Choose visibility:
   - **Visible** (default) - stays in the main list with an "archived" watermark
   - **Hidden** - removed from the dashboard, widgets, and lists
6. Click **"Save"**

**Archived vehicles**:
- Service history remains intact
- Can be restored to active status

**To View Archived Vehicles**:
- Go to **Settings → Archived Vehicles**
- Click **"Restore"** to bring back to active status
- **Export** a vehicle's data before deleting it, so the history survives even
  if the record does not

**Archiving Several at Once**:

From the dashboard, select multiple vehicles and archive them in one pass with a
shared reason and visibility. Handy after selling off a batch or cleaning up a
garage you inherited from an import.

**Auto-Archiving**:

**Settings → System → Auto-archive inactive vehicles** archives anything with no
fuel, service, odometer, or hours activity after N days. Set `0` to disable,
which is the default. It runs daily when the scheduler is enabled.

> This setting is instance-wide. It applies to every vehicle on the instance,
> including other users', so on a shared instance agree on the number first.

---

## Deleting Vehicles

**⚠️ WARNING: Deleting is permanent!**

Deleting a vehicle removes:
- Vehicle record
- All service records
- All fuel entries
- All documents and photos
- All reminders
- **This cannot be undone!**

**Recommended**: Use **Archive** instead of **Delete** to preserve historical data.

**How to Delete**:

1. Go to vehicle detail page
2. Click **"Remove"** (red button in the actions row)
3. Choose **Delete** rather than **Archive**
4. Confirm when prompted

---

## Organizing Vehicles

### Custom Nicknames

Give vehicles memorable names for quick identification:
- "Daily Driver" (most-used vehicle)
- "Weekend Toy" (fun car)
- "Winter Beater" (seasonal vehicle)
- "The Van" (family vehicle)
- "Project Car" (restoration in progress)

Nicknames display prominently on dashboard cards.

### Sorting and Filtering

Sort dashboard vehicle cards by:
- **Name** - Alphabetical (A-Z)
- **Year** - Newest or oldest first
- **Maintenance** - Most overdue reminders first

If you have shared vehicles, a filter lets you show All Vehicles, My Vehicles, or Shared With Me.

---

## Vehicle Notes

Add free-form notes to any vehicle:

**Common Uses**:
- Known issues ("Transmission shifts rough when cold")
- Modifications ("Installed K&N cold air intake")
- Future plans ("Need new tires by spring")
- Quirks ("Requires 2 pumps on gas pedal to start in winter")

**How to Add Notes**:

1. Go to vehicle detail page
2. Click **"Notes"** tab
3. Click **"Add Note"**
4. Enter a date, an optional title, and the note content
5. Click **"Save Note"**

Each note records when it was created and last edited.

---

## Vehicle Recall Lookup

MyGarage automatically checks for open recalls (U.S. vehicles only):

1. Go to vehicle detail page
2. Click **"Recalls"** tab
3. MyGarage queries NHTSA recall database by VIN
4. Displays:
   - **Open Recalls** - Safety issues not yet fixed
   - **Recall Description** - What's wrong
   - **Remedy** - How to fix (usually free at dealer)
   - **Affected Components**
5. Mark recalls as completed when repaired

**Note**: Recall data only available for vehicles with valid VINs in the NHTSA database (U.S. market vehicles).

---

## Exporting Vehicle Data

Export individual vehicle data:

1. Go to vehicle detail page
2. Click **"Export"** button
3. Select format:
   - **PDF** - Full vehicle report with photos, service history, fuel logs
   - **CSV** - Service and fuel data for spreadsheets
   - **JSON** - Complete data export (for backup or migration)
4. Choose date range (e.g., "Last Year", "All Time")
5. Click **"Download"**

**Use Cases**:
- Tax documentation (service expenses)
- Vehicle sale records (complete maintenance history)
- Insurance claims (documented service history)
- Warranty claims (proof of maintenance)
- Personal backup

---

## Sharing and Transferring Vehicles

Vehicles are shared and transferred between MyGarage user accounts (multi-user mode). There are no public links or QR codes.

- **Share** - Grant another user read or write access without changing ownership, from the vehicle's **Sharing** tab.
- **Transfer** - An admin reassigns ownership to another user account. Ownership moves immediately and the vehicle's history stays with it.

See [Family Multi-User](Family-Multi-User) for details.

To hand records to someone without an account, use **Export** (PDF/CSV/JSON) above.

---

## Need Help?

- **VIN Decoder Issues** - See [Troubleshooting Guide](Troubleshooting.md#vin-decoder-errors)
- **Photo Upload Problems** - See [Troubleshooting Guide](Troubleshooting.md#file-upload-issues)
- **FAQ** - Common questions at [FAQ](FAQ)
- **Community** - [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions)

---

**Next**: Learn about [Service Records](Service-Records) or explore [Fuel Tracking](Fuel-Tracking).
