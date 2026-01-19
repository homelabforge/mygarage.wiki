# Fuel Tracking

Track fuel economy, fill-ups, and fuel costs to understand your vehicle's efficiency and operating expenses.

---

## Why Track Fuel?

- **Monitor Fuel Economy** - Identify trends and detect issues early
- **Budget Fuel Costs** - Track monthly/annual fuel expenses
- **Detect Problems** - Sudden MPG drops indicate mechanical issues
- **Compare Vehicles** - See which vehicle is most economical
- **Tax Deductions** - Track business mileage and fuel costs
- **Optimize Driving** - Identify behaviors that improve efficiency

---

## Adding Fuel Entries

### Quick Add

1. From dashboard, click vehicle card → **"Add Fuel"**
2. Fill in required fields:
   - **Fill-Up Date** - When you filled up (defaults to today)
   - **Odometer Reading** - Current mileage **(required for MPG)**
   - **Gallons** - Amount of fuel added **(required)**
   - **Full Tank?** - Check if filled to full **(required for accurate MPG)**
3. Add optional details:
   - **Price per Gallon** - Cost per unit (auto-calculates total)
   - **Total Cost** - Total amount paid (manual override)
   - **Gas Station** - Where you filled up
   - **Fuel Grade** - Regular, Mid-Grade, Premium, Diesel, E85
4. Click **"Save"**

MyGarage automatically calculates:
- ✅ **MPG** (Miles Per Gallon) - Based on distance since last fill-up
- ✅ **Cost per Mile** - Fuel cost divided by miles driven
- ✅ **Cost per Gallon** - If you enter total cost without price per gallon

### Detailed Fuel Entry

For comprehensive tracking:

1. Go to vehicle detail page → **"Fuel History"** tab
2. Click **"Add Fill-Up"**
3. Fill in all fields:

**Fill-Up Details**:
- **Date** - When filled up
- **Odometer Reading** - Current mileage **(critical for MPG calculation)**
- **Trip Odometer** - Distance since last fill (optional, for verification)
- **Gallons/Liters** - Fuel quantity **(required)**
- **Full Tank?** - Did you fill to full? **(check for accurate MPG)**

**Pricing**:
- **Price per Gallon/Liter** - Unit cost
- **Total Cost** - Total amount paid
- **Payment Method** - Cash, Credit Card, Fleet Card

**Location**:
- **Gas Station** - Brand/name (e.g., "Shell", "Costco", "BP")
- **Address** - Station location (optional)
- **Fuel Grade** - Regular (87), Mid-Grade (89), Premium (91+), Diesel

**Conditions** (optional but useful for analysis):
- **Driving Conditions** - Highway, City, Mixed
- **AC Usage** - On, Off
- **Cargo Load** - Empty, Light, Heavy
- **Tire Pressure** - If you checked (e.g., "35 PSI")

**Notes**:
- Free-form notes (e.g., "Long highway trip to Denver", "A/C broken, MPG should be higher")

4. Click **"Save Fill-Up"**

---

## Understanding MPG Calculations

MyGarage calculates MPG using the **distance-per-volume method**:

### How MPG is Calculated

```
MPG = (Current Odometer - Previous Odometer) / Gallons Added
```

**Example**:
- Previous fill-up: 45,000 miles
- Current fill-up: 45,350 miles
- Gallons added: 12.5 gallons

**Calculation**:
```
MPG = (45,350 - 45,000) / 12.5
MPG = 350 / 12.5
MPG = 28.0 MPG
```

### Requirements for Accurate MPG

✅ **Full tank fills** - MPG calculation requires filling to full each time
✅ **Accurate odometer** - Record mileage precisely
✅ **Consistent fill method** - Always fill until pump auto-stops
✅ **2+ fill-ups** - First fill-up has no MPG (needs previous baseline)

❌ **Partial fills skew data** - Adds fuel without accurate distance measurement

### First Fill-Up

The **first fuel entry for a vehicle has no MPG** because there's no previous fill-up to compare against. Starting with the **second fill-up**, MyGarage calculates MPG.

**Example Timeline**:
- **Fill-Up #1**: 45,000 miles, 12.0 gallons → **No MPG** (baseline)
- **Fill-Up #2**: 45,350 miles, 12.5 gallons → **28.0 MPG** (first calculation)
- **Fill-Up #3**: 45,700 miles, 13.0 gallons → **26.9 MPG**

---

## Partial Fill-Ups

If you can't fill to full (e.g., budget constraints, topping off), you can still track fuel costs:

1. Add fill-up as usual
2. **Uncheck "Full Tank?"**
3. Enter gallons and cost
4. Click **"Save"**

**Limitations**:
- ❌ No MPG calculated for partial fills
- ❌ Next full fill-up MPG may be inaccurate (spans multiple fill-ups)
- ✅ Fuel costs still tracked

**Best Practice**: Mark as partial fill, and MyGarage will skip this entry when calculating MPG trends.

---

## Fuel Grades & Types

MyGarage supports multiple fuel types:

### Gasoline
- **Regular (87 octane)** - Most common
- **Mid-Grade (89 octane)** - Some vehicles recommend
- **Premium (91-93 octane)** - High-performance, luxury vehicles
- **E85 (85% ethanol)** - Flex-fuel vehicles

### Diesel
- **Diesel #2** - Standard diesel fuel
- **Biodiesel (B5, B20)** - Renewable diesel blend

### Propane (Fifth Wheels & RVs)

- **Propane** - For fifth wheel and RV vehicles
  - Tracked separately from regular fuel
  - Dedicated propane tab (visible for RVs and Fifth Wheels)
  - Track bottle size, cost, price per unit, vendor
  - Analytics show propane spending trends and cost per gallon

**How to Track Propane**:
1. Add vehicle as type "RV" or "FifthWheel"
2. Navigate to vehicle detail page
3. Click **"Propane"** tab (only visible for RVs and fifth wheels)
4. Click **"Add Propane Fill"**
5. Fill in:
   - **Date** - When filled
   - **Propane Gallons** - Bottle size (required)
   - **Cost** - Total cost (required)
   - **Price per Unit** - Auto-calculated or manual entry
   - **Vendor** - Where you filled (optional)
   - **Notes** - Any additional details
6. Click **"Save"**

**Note**: RVs can track both motor fuel (diesel/gasoline) AND propane separately. Fifth wheels only track propane (no motor fuel or odometer).

### Electric Vehicles (EVs)

MyGarage now supports **Electric** and **Hybrid** vehicles with smart charging tracking:

**Supported Vehicle Types**:
- **Electric** - Pure electric vehicles (track kWh only)
- **Hybrid** - Plug-in hybrids (track both gallons AND kWh)

**How to Track EV Charging**:
1. Add vehicle as type "Electric" or "Hybrid"
2. Navigate to vehicle detail page
3. Click **"Fuel"** tab (shows smart form based on vehicle type)
4. Click **"Add Fuel/Charging Record"**
5. Fill in required fields:
   - **Date** - When you charged
   - **Odometer Reading** - Current mileage (required for efficiency calculations)
   - **kWh Added** - Energy charged (required for electric vehicles)
   - **Gallons** - For hybrid vehicles only (optional for pure electric)
6. Add optional pricing:
   - **Price per kWh** - Cost per kilowatt-hour (e.g., $0.12)
   - **Total Cost** - Total amount paid (auto-calculated from kWh × price)
7. Click **"Save"**

**Smart Form Behavior**:
- **Electric vehicles**: Form shows kWh field only (hides gallons, full tank checkbox, hauling checkbox)
- **Hybrid vehicles**: Form shows BOTH gallons and kWh fields (track gas and electric usage)
- **Form auto-calculates**: Total cost from kWh × price per kWh

**EV Analytics**:
- **kWh/100mi** - Energy efficiency (replaces MPG for electric vehicles)
- **Charging costs** - Total spent on electricity vs gasoline (for hybrids)
- **Cost per mile** - Operating cost for electric driving
- **Monthly trends** - Visualize charging patterns and costs

### Alternative Fuels

**Coming Soon** ⏳:
- **Hydrogen (kg)** - Planned for future release

Currently, MyGarage supports gasoline, diesel, propane, and electric (kWh) tracking.

**Tracking Different Fuel Types**:
- Useful for flex-fuel vehicles (can use E85 or regular)
- Compare costs/efficiency between fuel grades
- Track premium vs regular performance difference

---

## Fuel Analytics

MyGarage provides rich analytics for fuel tracking:

### Fuel Economy Trends

**MPG Over Time** (line chart):
- Visualize MPG trends month-by-month
- Identify seasonal variations (winter MPG drops)
- Detect sudden changes (may indicate issues)

**Average MPG**:
- **Last 3 fill-ups** - Recent short-term average
- **Last 10 fill-ups** - Medium-term average
- **Last 12 months** - Long-term average
- **Lifetime** - All-time vehicle average

### Cost Analysis

**Fuel Cost Over Time** (bar chart):
- Monthly fuel spending
- Compare year-over-year costs
- Budget planning

**Cost per Mile**:
- Total fuel cost ÷ total miles driven
- True cost of driving
- Compare against service costs for total operating expense

**Price per Gallon Trends**:
- Track fuel price changes over time
- Find cheapest gas stations
- Identify price seasonality

### Driving Patterns

**Highway vs City MPG**:
- Filter by driving conditions
- Compare efficiency in different scenarios

**Fuel Efficiency by Month**:
- Identify seasonal patterns
- Winter: Lower MPG (cold starts, snow)
- Summer: Better MPG (warmer weather, less idling)

### Station Comparison

**Gas Station Performance**:
- Compare MPG by gas station brand
- Identify "bad gas" stations (ethanol content, quality)
- Find most cost-effective stations

---

## Missed Fill-Ups

If you forgot to log a fill-up:

### Option 1: Estimate and Add

1. Check credit card/bank statement for date and cost
2. Estimate gallons based on tank size
3. Add fill-up with **"Estimated"** tag
4. Add note: "Estimated - forgot to log on date"

### Option 2: Skip and Continue

1. Add next fill-up as usual
2. MPG will be calculated over 2 fill-up intervals
3. MPG will be slightly off but still useful
4. Add note: "Missed previous fill-up, MPG over 2 tanks"

**Best Practice**: Set up **email/push notifications** to remind you to log fill-ups.

---

## Exporting Fuel Data

Generate fuel reports:

1. Go to **"Fuel History"** → **"Export"**
2. Select format:
   - **PDF** - Visual report with charts
   - **CSV** - Raw data for spreadsheets
   - **JSON** - Complete data export
3. Choose date range (e.g., "2024 Tax Year", "Last 12 Months")
4. Download report

**Use Cases**:
- Tax deductions (business mileage)
- Expense reports (company vehicle reimbursement)
- Personal budgeting
- Vehicle comparison (multiple vehicles)

---

## Fuel Reminders

Set up low fuel reminders:

1. Go to vehicle detail page → **"Reminders"** tab
2. Click **"Add Reminder"** → **"Low Fuel Reminder"**
3. Configure:
   - **Trigger** - Remind when fuel economy drops below X MPG
   - **Threshold** - e.g., "Alert if MPG < 25" (may indicate issue)
4. MyGarage alerts you if recent MPG falls below threshold

**Use Case**: Detect issues early (clogged air filter, bad spark plugs, dragging brakes).

---

## Fuel Tracking Best Practices

### Log Every Fill-Up

- ✅ **Always log** - Even on road trips, gas station apps, etc.
- ✅ **Record immediately** - Don't wait, you'll forget details
- ✅ **Use mobile app** (if available) - Log at the pump

### Fill to Full Every Time

- ✅ **Full tank** - Let pump auto-stop, don't round up
- ✅ **Consistent method** - Same pump nozzle depth, same station type
- ❌ **Don't top off** - Adds inconsistent amounts, skews MPG

### Record Accurate Odometer

- ✅ **Check before filling** - Record mileage before pumping
- ✅ **Use vehicle odometer** - Don't estimate from trip meter
- ❌ **Don't round** - 45,342 miles, not "about 45,000"

### Track Driving Conditions

Optional but useful:
- Highway trips (higher MPG)
- City driving (lower MPG)
- Towing/cargo (lower MPG)
- Weather (cold = lower MPG)

### Use Tags

Organize fill-ups with tags:
- **Road Trip** - Long-distance travel
- **Towing** - Hauling trailer/cargo
- **Winter** - Cold weather fill-ups
- **Highway Only** - Pure highway driving

---

## Troubleshooting MPG Issues

### MPG Suddenly Dropped

**Possible Causes**:
- Clogged air filter → Replace filter
- Bad spark plugs → Replace plugs
- Low tire pressure → Check/inflate tires
- Dirty fuel injectors → Use fuel system cleaner
- Oxygen sensor failure → Check engine light, scan codes
- Driving habits changed → More city driving, aggressive acceleration

**Action**:
1. Check service records - When was last tune-up?
2. Compare recent fill-ups - Sudden drop or gradual?
3. Inspect vehicle - Tire pressure, air filter, check engine light
4. Add service record if repair performed

### Inaccurate MPG Calculation

**Possible Causes**:
- Missed fill-up → Recalculates over 2 tanks
- Partial fill → Uncheck "Full Tank?" to exclude from MPG
- Odometer error → Verify odometer reading accuracy
- Different pump shutoff → Some pumps shut off early/late

**Action**:
1. Review recent fill-ups for errors
2. Edit fill-up to correct odometer or gallons
3. Mark partial fills appropriately

### Wildly High MPG (e.g., 60 MPG on a truck)

**Possible Causes**:
- Missed fill-up (shows 2x distance on 1 tank)
- Odometer entry error (extra digit)
- Gallons entry error (half the actual amount)

**Action**:
1. Review last 2 fill-ups
2. Check for missed fill-up between them
3. Verify odometer readings
4. Correct errors

---

## Fuel Economy Tips

Improve MPG with these tips:

### Driving Habits
- ✅ **Accelerate gently** - Avoid jackrabbit starts
- ✅ **Maintain steady speed** - Use cruise control on highway
- ✅ **Coast to stops** - Don't brake aggressively
- ✅ **Avoid idling** - Turn off engine if stopped > 1 minute

### Vehicle Maintenance
- ✅ **Proper tire pressure** - Check monthly, inflate to spec
- ✅ **Clean air filter** - Replace every 12,000-15,000 miles
- ✅ **Synthetic oil** - Reduces friction, improves efficiency
- ✅ **Tune-ups** - Replace spark plugs on schedule

### Reduce Weight & Drag
- ✅ **Remove roof racks** - When not in use
- ✅ **Clear trunk** - Remove unnecessary cargo
- ✅ **Windows up at highway speeds** - Reduces drag

---

## Need Help?

- **MPG Not Calculating** - See [FAQ](FAQ.md#mpg-issues)
- **Import Fuel Data** - See [Troubleshooting Guide](Troubleshooting.md#import-fuel-logs)
- **Community** - [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions)

---

**Next**: Learn about [Document Management](Documents.md) or explore [Authentication](Authentication.md).
