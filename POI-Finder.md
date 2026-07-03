# POI Finder

Discover nearby points of interest for your vehicle including auto shops, EV charging stations, and fuel stations.

---

## Overview

The POI (Points of Interest) Finder helps you locate:

- **Auto/RV Shops** - Repair shops, dealerships, service centers
- **EV Charging Stations** - Electric vehicle charging locations with connector and speed info
- **Fuel Stations** - Gas stations with price information

Access POI Finder from:
- Desktop: **"Find POI"** in header navigation
- Mobile: **"POI"** icon in bottom navigation

---

## Using POI Finder

### Basic Search

1. Navigate to **POI Finder** page
2. Allow location access when prompted (or enter address manually)
3. POI Finder automatically searches within 5 miles of your location
4. Results display in a list or interactive map

### Category Toggles

Filter results by category using toggle switches:

- **Green** = Category enabled (showing results)
- **Red** = Category disabled (hidden)

Multiple categories can be active simultaneously.

### View Modes

**List View**
- 2-column grid layout (responsive 1-column on mobile)
- POI cards with name, address, distance, and category badge
- Quick-save buttons to add to address book

**Map View**
- Interactive Leaflet map with OpenStreetMap tiles
- Color-coded markers by category
- Marker clustering for dense areas
- Click marker to view details
- Click card to highlight on map

Toggle between views using the Map/List button.

---

## POI Categories

### Auto/RV Shops

Information displayed:
- Shop name
- Address
- Phone number
- Website (if available)
- Distance from your location
- Rating (if available from provider)

### EV Charging Stations

Additional metadata:
- **Connector Types** - CCS, CHAdeMO, J1772, Tesla, etc.
- **Charging Speed** - Level 2, DC Fast Charging, etc.
- **Network** - ChargePoint, Electrify America, Tesla Supercharger, etc.
- **Availability** - Number of ports (when available)

### Fuel Stations

Additional metadata:
- **Fuel Types** - Regular, Mid-Grade, Premium, Diesel
- **Prices** - Per gallon (when available from provider)
- **Brand** - Shell, Chevron, BP, etc.

---

## Search Providers

POI Finder supports multiple data providers. Configure in **Settings → Integrations**.

### Available Providers

| Provider | Categories | API Key Required | Free Tier |
|----------|-----------|------------------|-----------|
| OpenStreetMap | All | No | Unlimited |
| TomTom | All | Yes | 2,500/day |
| Google Places | All | Yes | $200/month credit |
| Yelp Fusion | Shops | Yes | 5,000/day |
| Foursquare | All | Yes | 950/day |

### Provider Priority

Providers are queried in priority order:
1. First available provider with valid API key is used
2. If it fails or hits quota, next provider is tried
3. OpenStreetMap always available as fallback

### Configuring Providers

1. Go to **Settings → Integrations**
2. Find the provider you want to enable
3. Enter your API key
4. Click **"Test"** to verify
5. Drag to reorder priority

---

## Saving POIs

### Save to Address Book

1. Find a POI you want to save
2. Click the **Save** icon (bookmark/star)
3. POI is added to your address book
4. Icon changes to checkmark (saved)

### Saved POIs

Saved POIs appear in:
- Address book for vendor autocomplete
- Service visit vendor selection
- Future POI Finder searches (marked as saved)

---

## Interactive Map

### Navigation

- **Pan**: Click and drag
- **Zoom**: Scroll wheel or +/- buttons
- **Reset**: Click "Reset View" to center on your location

### Markers

- Markers are color-coded by category
- Click marker to see POI popup with details
- Clusters show count when zoomed out

### Map/List Sync

- Click a POI card to highlight its marker on map
- Click a marker to scroll to its card in list view

---

## Settings

### Location

POI Finder uses your browser's geolocation API:
- First search prompts for location permission
- Location is used only for distance calculations
- No location data is stored or transmitted beyond the search

### Search Radius

Default search radius is 5 miles (8 km) from your location, and respects your unit preference.

### Provider API Keys

Manage API keys in **Settings → Integrations**:
- Add/remove provider API keys
- Test API key validity
- View usage statistics (where available)

---

## Tips

### For EV Owners

- Enable only "EV Charging" category for focused results
- Check connector types before driving to a station
- Save frequently-used stations to address book

### For Finding Shops

- Enable only "Auto Shops" for repair searches
- Check ratings and reviews (when available)
- Save your trusted shops for quick access

### For Road Trips

- Enable all categories for comprehensive coverage
- Use map view to plan stops along route
- Check fuel prices to find best deals

---

## Troubleshooting

### No Results

- Check that at least one category is enabled (green toggle)
- Verify location access is allowed in browser
- Try a different provider if current one returns no results

### Location Not Working

- Enable location services in browser settings
- Some browsers require HTTPS for geolocation
- Try refreshing the page and allowing location again

### Provider Errors

- Check API key is valid in Settings → Integrations
- Provider may have hit rate limit (try again later)
- Try disabling problematic provider to use fallback

---

## Privacy

- Location data is only used for nearby searches
- No location history is stored
- Provider API keys are stored locally (never transmitted to MyGarage servers)
- Saved POIs are stored in your local database only

---

**Next**: Learn about [Service Visits](Service-Records) or [Fuel Tracking](Fuel-Tracking).
