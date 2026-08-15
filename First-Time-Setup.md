# First Time Setup

Welcome to MyGarage! This guide walks you through your first login and helps you add your first vehicle, service visit, and fuel entry.

---

## Initial Access

After starting MyGarage for the first time, navigate to:

```
http://localhost:8686
```

Or if you're accessing remotely:

```
http://your-server-ip:8686
```

---

## Authentication Mode Selection

On first launch, MyGarage defaults to **no authentication mode** for easy initial setup.

### Understanding Auth Modes

**No Authentication (Default)**:
- ⚠️ **Development/testing only**
- Anyone with the URL can access your data
- Red warning banner displayed in the interface
- **Do not use if exposed to the internet**

**Local Authentication**:
- Traditional username/password
- JWT-based sessions
- Best for single-user or family deployments
- Enable in **Settings → System**

**OIDC/SSO Authentication**:
- Integrate with Authentik, Keycloak, Google, Azure AD, or any OIDC provider
- Single sign-on
- Best for multi-user deployments
- Configure in **Settings → System → OIDC**

### Switching Authentication Modes

To enable local authentication:

1. Visit **Settings → System**
2. Change **Authentication Mode** to **Local** and save (takes effect immediately)
3. Visit the web interface — you'll see a registration page
4. Create your first user account

For detailed OIDC setup, see [Authentication Guide](Authentication).

---

## Adding Your First Vehicle

### Option 1: Using VIN Decoder (Recommended)

1. Click **"Add Vehicle"** from the dashboard
2. Enter your 17-character VIN (Vehicle Identification Number)
   - Example: `1HGBH41JXMN109186`
3. Click **"Decode VIN"**
4. MyGarage automatically fills in:
   - Year
   - Make
   - Model
   - Trim
   - Engine type
   - Transmission
5. Add optional information:
   - **Nickname** (e.g., "Daily Driver", "Weekend Cruiser")
   - **License Plate**
   - **Color**
   - **Purchase Date**
   - **Purchase Price**
   - **Current Odometer Reading**
6. Upload a photo (optional but recommended)
7. Click **"Save Vehicle"**

### Option 2: Manual Entry

If your VIN doesn't decode (older vehicles, motorcycles, etc.):

1. Click **"Add Vehicle"**
2. Click **"Enter Manually"**
3. Fill in vehicle details:
   - Year **(required)**
   - Make **(required)**
   - Model **(required)**
   - Trim, color, etc. (optional)
4. Click **"Save Vehicle"**

---

## Adding Your First Service Visit

Once you've added a vehicle:

1. Click on the vehicle card from the dashboard
2. Go to the **"Service History"** tab
3. Click **"Add Service"**
4. Fill in the visit details:
   - **Service Date** - When was the service performed?
   - **Odometer Reading** - Current mileage
   - **Vendor** - "Jiffy Lube", "DIY", or search for saved vendors
5. Add line items (one per service performed):
   - Click **"Add Line Item"**
   - **Description** - "Oil change - Mobil 1 synthetic 5W-30"
   - **Category** - Routine Maintenance
   - **Service Type** - Oil Change
   - **Cost** - $45.99
6. Add tax and fees (optional):
   - Tax Amount, Shop Supplies, Misc Fees
7. **Attach Receipt** (optional):
   - Click "Upload" in Attachments section
   - Select photo or PDF of receipt
   - MyGarage will auto-extract text via OCR
8. Click **"Save"**

### Service Visit Best Practices

- **Be consistent with odometer readings** - This helps track mileage trends
- **Attach receipts** - Useful for warranty claims and resale value
- **Include all line items** - Match your receipt for accurate totals
- **Set up maintenance schedule** - MyGarage can remind you when service is due

---

## Adding Your First Fuel Entry

Track fuel economy and fill-up history:

1. Click on your vehicle from the dashboard
2. Go to the **"Fuel History"** tab
3. Click **"Add Fill-Up"**
4. Enter fill-up details:
   - **Date** - When did you fill up?
   - **Odometer Reading** - Current mileage
   - **Gallons** - How much fuel did you add?
   - **Price per Gallon** - $3.45
   - **Total Cost** - Auto-calculated ($3.45 × gallons)
   - **Gas Station** - "Shell", "Costco", etc.
   - **Full Tank?** - Check if you filled to full (required for MPG calculation)
5. Click **"Save Fill-Up"**

### Fuel Tracking Tips

- **Mark full tanks accurately** - Partial fills are fine; their fuel is folded into the next full tank's economy automatically
- **Record odometer precisely** - Accuracy matters for fuel economy calculations
- **First fill-up won't show MPG** - You need at least 2 fill-ups to calculate MPG
- **Track consistently** - The more data, the better your analytics

---

## Understanding the Dashboard

After adding your vehicle, the dashboard displays:

### Vehicle Cards

- **Photo** - Vehicle image (if uploaded)
- **Nickname/Name** - Quick identification
- **Last Service** - Days since last maintenance
- **Fuel Economy** - Recent MPG average
- **Quick Actions** - Add service, add fuel, view details

### Statistics Overview

- **Total Vehicles** - Number of vehicles tracked
- **Total Service Visits** - All maintenance across all vehicles
- **Total Spent** - Sum of all service costs and fuel
- **Average MPG** - Across all vehicles (if tracking fuel)

### Recent Activity

- Timeline of recent services, fuel fill-ups, and reminders
- Click any item to view full details

---

## Setting Up Service Reminders

Never miss an oil change or inspection:

1. Go to your vehicle's detail page
2. Click the **"Reminders"** tab
3. Click **"Add Reminder"**
4. Configure reminder:
   - **Reminder Type** - Oil Change, Tire Rotation, Inspection, etc.
   - **Remind By** - Odometer interval (e.g., every 5,000 miles) or time interval (e.g., every 6 months)
   - **Last Performed** - When was it last done?
   - **Next Due** - Auto-calculated based on interval
5. Click **"Save Reminder"**

MyGarage will display alerts on the dashboard when reminders are due.

---

## Uploading Important Documents

Store registration, insurance, and owner's manuals:

1. Go to your vehicle's detail page
2. Click the **"Documents"** tab
3. Click **"Upload Document"**
4. Select document type:
   - **Registration**
   - **Insurance**
   - **Owner's Manual**
   - **Warranty**
   - **Other**
5. Upload file (PDF, JPG, PNG)
6. MyGarage automatically extracts text via OCR for searchability
7. Click **"Save Document"**

---

## Next Steps

Now that you've set up your first vehicle, explore these features:

- **Analytics** - View fuel economy trends, spending over time, and service frequency charts
- **Export Data** - Backup your data as JSON or CSV
- **Multi-Vehicle Comparison** - Compare fuel economy and costs across vehicles
- **Appearance** - Light/dark toggle in the top bar; six accent colours under the gear icon → Quick Settings
- **Authentication** - Switch to local or OIDC mode for security (see [Authentication](Authentication))

---

## Need Help?

- **Troubleshooting** - See [Troubleshooting Guide](Troubleshooting)
- **FAQ** - Common questions at [FAQ](FAQ)
- **Community Support** - Ask questions on [GitHub Discussions](https://github.com/homelabforge/mygarage/discussions)
- **Bug Reports** - Report issues on [GitHub Issues](https://github.com/homelabforge/mygarage/issues)

---

**Next**: Learn more about [Managing Vehicles](Managing-Vehicles) or dive into [Service Visits](Service-Records).
