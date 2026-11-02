# Fifth Wheels & RV Tracking

Complete guide to tracking fifth wheels, RVs, and trailers in MyGarage with specialized features for recreational vehicles.

---

## Overview

MyGarage provides specialized tracking for different types of recreational vehicles:

| Vehicle Type | Fuel Log | Odometer | Propane | Spot Rentals |
|--------------|----------|----------|---------|--------------|
| **RV (Motorized)** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| **Fifth Wheel** | ❌ No | ❌ No | ✅ Yes | ✅ Yes |
| **Travel Trailer** | ❌ No | ❌ No | ✅ Yes | ✅ Yes |
| **Trailer** | ❌ No | ❌ No | ❌ No | ❌ No |

Propane fills live under the vehicle's **Fuel** tab. For a fifth wheel or travel trailer that tab holds only propane.

**Why Different Tracking?**
- **RVs are motorized** - Have engines and odometers, track like regular vehicles. Also have propane systems for heating/cooking
- **Fifth wheels and travel trailers are towed** - No odometer; propane and spot rentals instead
- **Trailers are towed** - No fuel, no odometer, no propane and no spot rentals

---

## Adding a Fifth Wheel

### Step 1: Add Vehicle

1. Click **Add Vehicle** from dashboard
2. Enter the **VIN** (required, 17 characters; it may not decode properly) and click **Next**
3. Select **Vehicle Type**: **Fifth Wheel**, and fill in details:
   - **Year** (e.g., 2022)
   - **Make** (e.g., Grand Design, Keystone, Forest River)
   - **Model** (e.g., Reflection, Montana, Cougar)
   - **Nickname** (e.g., "Home on Wheels", "Weekend Warrior")
4. Add purchase info and photos
5. Click **Create Vehicle**

### Step 2: Set Up Tracking

After adding, you'll see specialized tabs:
- ❌ **No fuel log** (uses propane instead)
- ❌ **No Odometer or Tires tab** (non-motorized)
- ✅ **Fuel** tab, propane fills only (track propane bottles)
- ✅ **Financial → Spot Rentals** (track campground costs)
- ✅ **Maintenance → Service** (maintenance and repairs)
- ✅ **Media → Documents** (registration, insurance, manuals)

---

## Propane Tracking

### Why Propane-Only Tracking?

Both RVs and fifth wheels use propane for appliances, heating, and cooking. Tracking propane separately:
- ✅ Accurately tracks propane costs
- ✅ No mileage required for propane fills
- ✅ Shows propane spending trends in analytics (fifth wheels)

### Adding Propane Fills

1. Go to RV or fifth wheel detail page
2. Open the **Fuel** tab (on an RV, **Fuel → Propane**)
3. Click **Add Propane**
4. Fill in:
   - **Date** - When you filled
   - **Propane** - Gallons or liters, matching your unit preference (e.g., 7.5, 10, 20, 30 gallons). Or pick a **Tank Size** and **Number of Tanks** under **Tank Information (Optional)** and the volume is filled in
   - **Price per** gallon or liter
   - **Total Cost** - Calculated from volume × price, or type what you paid
5. Add optional fields:
   - **Vendor/Location** - Where you filled (e.g., "U-Haul", "Tractor Supply", "RV Park")
   - **Notes** - Any additional details
6. Click **Create**

On a phone, **Quick Entry** offers **Propane** and **Service Visit** for a fifth wheel or travel trailer, with no **Fuel Up** or **Mileage**.

To watch tank levels live with Mopeka sensors, see [LiveLink: Propane Tanks](LiveLink#propane-tanks-mopeka).

### Propane Analytics

A fifth wheel's **Analytics** page has a **Propane Analysis** section (volume and price shown in your unit preference, gallons or liters):
- **Total Spent** - Lifetime propane costs
- **Total (gal)** - Cumulative propane purchased
- **Avg Price/gal** - Average cost over time
- **Monthly Propane Costs** - Chart of spending by month

**Use Cases**:
- Budget monthly propane costs
- Find best propane vendors
- Track seasonal usage patterns (winter = more propane)

---

## Spot Rental Tracking

Track RV park, campground, and storage lot costs with detailed billing entries.

### Adding a Spot Rental

1. Go to vehicle detail page
2. Open **Financial → Spot Rentals**
3. Click **Add Rental**
4. Fill in rental details:
   - **Location/Facility Name** - RV park name (autocomplete from address book)
   - **Address** - Auto-fills from address book or enter manually
   - **Check-In Date** - When you arrived
   - **Check-Out Date** - When you left (leave blank if ongoing)
   - **Rate Type** - **Nightly**, **Weekly** or **Monthly**, with its rate, plus **Electric**, **Water** and **Waste**
   - **Amenities** - WiFi, Full Hookups, 50amp, Pool, etc.
   - **Notes** - Any additional details
5. Click **Create**

**Address Book Integration**:
- Start typing location name to search your address book
- Selecting from address book auto-fills the address
- After creating new rental, you'll be prompted to save location to address book
- Future rentals at same location auto-fill from address book

### Adding Billing Entries

For a monthly rental (**Rate Type** **Monthly**), add a billing entry for each bill:

1. Find rental in **"Spot Rentals"** tab
2. Click **"Add Billing"** button on rental card
3. Fill in billing details:
   - **Billing Date** - When this bill was due
   - **Monthly Rate** - Base rent for the period
   - **Electric** - Electricity charges (if not included)
   - **Water** - Water charges (if not included)
   - **Waste** - Sewer/waste charges (if not included)
   - **Total** - Auto-calculated (monthly + utilities)
   - **Notes** - Any additional charges or details
4. Click **Create**

**Billing Summary**:
- **Total Billed** - Sum of all billing entries
- **Billing Periods** - Count of entries
- **Monthly Avg** - Total ÷ billing periods
- **Last Billing** - Most recent entry shown by default

**Expand/Collapse**:
- Click **View All N Billings** (shown with two or more entries) to see full history
- Edit or delete individual billing entries
- Track utilities separately from base rent

### Spot Rental Analytics

A fifth wheel's **Analytics** page has a **Spot Rental Analysis** section, built from billing entries:
- **Total Cost** - Lifetime spot rental expenses
- **Billing Periods** - Number of billing periods
- **Monthly Average** - Average cost per period
- **Monthly Spot Rental Costs** - Stacked bar chart showing:
  - Monthly rate (blue)
  - Electric (yellow)
  - Water (green)
  - Waste (purple)

**Use Cases**:
- Budget monthly RV park costs
- Track utility expenses over time
- Identify seasonal rate changes

---

## RV vs Fifth Wheel Differences

### RV (Motorized - Class A, B, C)

**Tracked Like Regular Vehicles**:
- ✅ Fuel tracking (diesel or gasoline)
- ✅ Odometer tracking (mileage-based)
- ✅ MPG calculations (fuel economy)
- ✅ Propane tracking (for appliances, heating, cooking)
- ✅ Service records (engine, transmission, chassis)
- ✅ Spot rentals (when parked long-term)

**RV Advantages**:
- Complete fuel economy analysis
- Separate propane tracking for RV systems
- Mileage-based service reminders
- Cost per mile calculations
- Detect mechanical issues via MPG drops

### Fifth Wheel (Non-Motorized)

**Specialized Tracking**:
- ✅ Propane tracking (separate from tow vehicle fuel)
- ✅ Spot rentals (RV park billing)
- ✅ Service records (appliances, awnings, slides, etc.)
- ❌ No fuel tracking (no engine)
- ❌ No odometer (towed by separate vehicle)
- ❌ No MPG (doesn't apply)

**Fifth Wheel Advantages**:
- Accurate propane cost tracking
- Detailed billing for long-term stays
- No confusing fuel/odometer entries
- Analytics focused on relevant metrics (propane, rentals)

---

## Service Records for Fifth Wheels

Track maintenance and repairs specific to fifth wheels:

### Common Fifth Wheel Services

**Appliances**:
- Refrigerator service/repair
- Water heater maintenance
- Furnace inspection/cleaning
- A/C service and filter replacement
- Microwave/stove repair

**Exterior**:
- Roof seal inspection and resealing
- Awning repair or replacement
- Window seal maintenance
- Slide-out mechanism service
- Tire rotation and replacement

**Plumbing**:
- Water pump replacement
- Fresh water tank sanitization
- Grey/black tank sensor cleaning
- Faucet and fixture repairs
- Winterization service

**Electrical**:
- Battery replacement (house batteries)
- Solar panel installation/service
- Inverter maintenance
- Generator service (if equipped)
- 12V system diagnostics

**Propane System**:
- Propane leak testing
- Regulator replacement
- Line inspection
- Tank certification (every 10-12 years)

### Adding Service Records

1. Go to fifth wheel detail page
2. Open **Maintenance → Service**
3. Click **Log Service Visit**
4. Fill in details:
   - **Date** - When service was performed
   - **Vendor/Shop** - RV shop, mobile tech, DIY
   - A line item for each job: **Description** (what was done), **Category** and **Cost**
5. Click **Create**. To attach receipts or photos, edit the saved visit

**Service Reminders**:
- Set reminders based on **date only** (no mileage)
- Example: "Roof seal inspection every 6 months"
- Example: "Winterization by October 1st"
- Example: "Propane certification in 2026"

---

## Documents for Fifth Wheels

Store important fifth wheel documents:

### Required Documents
- **Registration** - State RV registration
- **Insurance** - Fifth wheel insurance policy
- **Warranty** - Manufacturer warranty documents
- **Owner's Manual** - Fifth wheel and appliance manuals

### Recommended Documents
- **Purchase Agreement** - Bill of sale
- **Inspection Reports** - Pre-purchase inspection
- **Service Records** - Receipts from RV shops
- **Winterization Checklist** - Annual winterization steps
- **Setup Instructions** - How to level, connect utilities

**Document Management**:
1. Go to fifth wheel detail page
2. Open **Media → Documents**
3. Click **Upload Document**
4. Select a **Document Type**
5. Upload PDF or image

---

## Address Book for RV Parks

Save frequently visited RV parks for quick access:

### Adding RV Parks to Address Book

1. Go to **Address Book** in the top navigation (**More** → **Contacts** on a phone)
2. Click **Add Contact**
3. Fill in details:
   - **Business Name** - RV park name
   - **Category** - Select "RV Park"
   - **Street Address**, **City**, **State**, **ZIP Code**
   - **Phone** - Contact number
   - **Website** - RV park website
   - **Notes** - Amenities, costs, recommendations
4. Click **Create**

**Or**: Save automatically when creating spot rentals:
- Create new spot rental with new location
- After saving, click **"Yes, Save"** when prompted
- Location saved to address book with "RV Park" category

### Using Address Book

When adding spot rentals:
1. Start typing RV park name
2. Autocomplete shows matching entries from your address book
3. Select entry from dropdown
4. Address auto-fills
5. Continue with check-in/check-out dates

**Benefits**:
- No re-typing addresses for return visits
- Consistent location names (no typos)
- Quick access to favorite RV parks
- Notes remind you of amenities and recommendations

---

## Analytics for Fifth Wheels

Analytics page shows specialized metrics for fifth wheels:

### What's Included
✅ **Propane Analysis**
- Total spent on propane
- Total volume purchased
- Average price per unit
- Monthly cost trend chart

✅ **Spot Rental Analysis**
- Total rental costs
- Number of billing periods
- Monthly average cost
- Stacked bar chart (base rent + utilities)

✅ **Service costs**
- **Monthly Cost Trend** - Service costs over time
- **Cost by Service Type**
- **Vendor Analysis** - Spending by vendor

### What's Excluded
❌ **Fuel Economy (MPG)** - Not applicable to fifth wheels
❌ **Cost per Mile** - No odometer tracking
❌ **Fuel Efficiency Alerts** - Fifth wheels don't use fuel

---

## Tips for Fifth Wheel Owners

### Propane Management
- ✅ **Fill before travel** - Always start trips with full propane
- ✅ **Track vendors** - Find best propane prices along routes
- ✅ **Monitor usage** - Identify propane-hungry appliances
- ✅ **Winter usage** - Expect higher propane costs for heating

### Spot Rental Billing
- ✅ **Add billing monthly** - Track each billing period separately
- ✅ **Compare parks** - Use analytics to find best value
- ✅ **Track utilities** - Identify parks with high electric costs
- ✅ **Long-term discounts** - Note any discounts in billing notes

### Service Records
- ✅ **Set date reminders** - No mileage-based reminders needed
- ✅ **Track warranty** - Note when warranty expires
- ✅ **DIY vs shop** - Compare costs for service types
- ✅ **Seasonal maintenance** - Winterization and de-winterization

---

## Frequently Asked Questions

### Why can't I track fuel for my fifth wheel?
Fifth wheels are non-motorized and don't have fuel tanks. They're towed by a separate vehicle (truck). Track the tow vehicle's fuel separately, and track fifth wheel propane in its Fuel tab.

### Can I track my tow vehicle and fifth wheel together?
Add them as separate vehicles:
- **Tow Vehicle** (e.g., Ford F-350) - Track fuel, odometer, service
- **Fifth Wheel** (e.g., Grand Design) - Track propane, spot rentals, service

Then link them: on the fifth wheel's **Overview**, click the **Trailer & Tow Vehicle** card (**Edit Tow Pairing**) and pick its **Tow Vehicle**. The tow vehicle then lists it under **Linked Trailers**.

### Do I need to enter mileage for fifth wheels?
No - fifth wheels don't have odometers. MyGarage doesn't require mileage for propane or spot rental entries.

### Can I track multiple fifth wheels?
Yes - add each fifth wheel as a separate vehicle. MyGarage supports unlimited vehicles.

### What if my RV park charges weekly instead of monthly?
Set the rental's **Rate Type** to **Weekly** (or **Nightly**) and enter that rate. Billing entries, which the spot rental analytics are built from, are only available for **Monthly** rentals.

---

## Need Help?

- **General Questions** - See [FAQ](FAQ)
- **Community** - [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions)

---

**Next**: Learn about [Fuel Tracking](Fuel-Tracking) or explore [Service Records](Service-Records).
