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
   - Fuel Type (Gasoline, Diesel, Propane, Hybrid)
   - Purchase Date
   - Purchase Price
   - Current Odometer
5. Click **"Save Vehicle"**

---

## Adding Vehicle Photos

### Primary Photo

1. Go to vehicle detail page
2. Click **"Edit Vehicle"**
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

Update vehicle details at any time:

1. Go to vehicle detail page
2. Click **"Edit Vehicle"** button (top-right)
3. Modify any fields:
   - Basic info (year, make, model, trim)
   - Identifiers (VIN, license plate, nickname)
   - Appearance (color, photos)
   - Purchase info (date, price)
   - Current odometer
4. Click **"Save Changes"**

**Note**: Editing core vehicle info (year, make, model) does not affect historical service records - they remain associated with the vehicle.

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
2. Click **"Edit Vehicle"**
3. Check **"Archive this vehicle"**
4. Optionally add **"Archive Reason"**:
   - Sold
   - Totaled
   - Donated
   - Scrapped
   - Stored (long-term)
5. Optionally add **"Archive Date"** (e.g., sale date)
6. Click **"Save"**

**Archived vehicles**:
- ❌ Do not appear on main dashboard
- ✅ Accessible via "Archived Vehicles" page
- ✅ Service history remains intact
- ✅ Can be restored to active status

**To View Archived Vehicles**:
- Go to **Settings → Archived Vehicles**
- Click **"Restore"** to bring back to active status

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
2. Click **"Edit Vehicle"**
3. Scroll to bottom
4. Click **"Delete Vehicle"** (red button)
5. Type vehicle name to confirm
6. Click **"Permanently Delete"**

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

### Vehicle Tags

Categorize vehicles with tags:
- **Status**: Active, Stored, Project, For Sale
- **Type**: Daily Driver, Weekend, Track, Show Car
- **Fuel Type**: Gas, Diesel, Propane, Hybrid
- **Custom tags**: Add your own categories

**How to Add Tags**:
1. Edit vehicle
2. Scroll to **"Tags"** section
3. Select existing tags or create new ones
4. Click **"Save"**

**Filter by Tags**:
- Dashboard → Filter panel → Select tags
- View only vehicles matching selected tags

### Sorting Vehicles

Sort dashboard vehicle cards by:
- **Name** - Alphabetical (A-Z)
- **Last Service** - Most recent first
- **Odometer** - Highest mileage first
- **Fuel Economy** - Best MPG first
- **Purchase Date** - Newest first
- **Custom Order** - Drag-and-drop to arrange manually

---

## Multi-Vehicle Comparison

Compare metrics across your garage:

1. Go to **Analytics → Vehicle Comparison**
2. Select 2-4 vehicles to compare
3. View side-by-side:
   - Total service costs
   - Average cost per service
   - Fuel economy (MPG)
   - Cost per mile driven
   - Service frequency
   - Most common service types
4. Export comparison report as PDF or CSV

**Use Cases**:
- Compare fuel economy between vehicles
- Identify which vehicle costs more to maintain
- Decide which vehicle to sell
- Track costs before/after modifications

---

## Vehicle Notes

Add free-form notes to any vehicle:

**Common Uses**:
- Known issues ("Transmission shifts rough when cold")
- Modifications ("Installed K&N cold air intake")
- Future plans ("Need new tires by spring")
- Quirks ("Requires 2 pumps on gas pedal to start in winter")
- Warranty info ("Bumper-to-bumper expires 3/2025")

**How to Add Notes**:

1. Go to vehicle detail page
2. Click **"Notes"** tab
3. Click **"Add Note"**
4. Enter note title and content (supports Markdown)
5. Optionally attach photos or documents
6. Click **"Save Note"**

**Notes Features**:
- Supports **Markdown** formatting (bold, lists, links)
- **Pinned notes** - Keep important notes at the top
- **Timestamped** - Auto-tracks when note was created/edited
- **Searchable** - Find notes via global search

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

## Sharing Vehicle Information

Share vehicle details with mechanics, buyers, or insurance:

1. Go to vehicle detail page
2. Click **"Share"** button
3. Choose sharing method:
   - **Public Link** - Generate read-only URL (no login required)
   - **PDF Report** - Download and email
   - **QR Code** - Print for easy mobile access
4. Set expiration (24 hours, 7 days, 30 days, never)
5. Copy link or download PDF

**Security**:
- Shared links are read-only (no edits possible)
- Can revoke access at any time
- No sensitive data exposed (purchase price hidden by default)
- Only shares selected vehicle (not entire garage)

---

## Vehicle Ownership Transfer

When selling a vehicle, transfer data to the new owner:

1. Go to vehicle detail page
2. Click **"Transfer Ownership"**
3. Enter new owner's email (they must have MyGarage account)
4. Choose what to transfer:
   - ✅ Service history
   - ✅ Fuel logs
   - ✅ Documents (registration, manuals)
   - ❌ Purchase price (optional - exclude for privacy)
   - ❌ Personal notes (optional)
5. Click **"Send Transfer Request"**
6. New owner accepts transfer
7. Vehicle removed from your garage, added to theirs

**Note**: This feature requires both parties to have MyGarage accounts. For one-time sharing, use **PDF Export** instead.

---

## Need Help?

- **VIN Decoder Issues** - See [Troubleshooting Guide](Troubleshooting.md#vin-decoder-errors)
- **Photo Upload Problems** - See [Troubleshooting Guide](Troubleshooting.md#file-upload-issues)
- **FAQ** - Common questions at [FAQ](FAQ.md)
- **Community** - [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions)

---

**Next**: Learn about [Service Records](Service-Records.md) or explore [Fuel Tracking](Fuel-Tracking.md).
