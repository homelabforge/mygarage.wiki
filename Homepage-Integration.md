# Homepage Integration

MyGarage exposes read-only widget endpoints for [gethomepage](https://gethomepage.dev/) (and any other dashboard that speaks `customapi`) so you can surface garage stats on your homelab dashboard.

## Requirements

- Auth mode must be `local` or `oidc`. Widget keys are per-user; `auth_mode=none` has no stable user identity and is intentionally unsupported.
- Homepage and MyGarage should share a Docker network (or at least a reachable hostname) so you can use an internal URL like `http://mygarage:8000`.

## Create a Widget API Key

1. Open MyGarage → **Settings → Integrations**.
2. Scroll to **Homepage / Widget API Keys** and click **New Key**.
3. Name it (e.g. `Homepage`).
4. Pick the scope:
   - **All my vehicles** — key sees every vehicle you currently own; new vehicles are included automatically.
   - **Selected vehicles only** — pick specific VINs; the key only ever reads those.
5. Click **Create Key**. The plaintext key is shown **once**. Copy it immediately — you cannot retrieve it again. Store it alongside your other homepage secrets.

Keys start with `mgwk_`. If a key ever leaks, revoke it from the same panel — the row stays for audit, but it stops working immediately.

## Endpoints

All endpoints require the `X-API-Key: mgwk_...` header and are rate-limited to 60 requests/minute per key.

| Endpoint | Returns |
|---|---|
| `GET /api/widget/summary` | Garage totals (vehicles, overdue/upcoming maintenance, fuel fill-ups, docs, notes, photos) |
| `GET /api/widget/vehicles` | List of VIN + label pairs the key can see |
| `GET /api/widget/vehicle/{vin}` | Per-vehicle rollup (odometer, MPG, maintenance counts, record totals) |

Homepage's `customapi` widget shows up to **4 fields per tile**. The API returns the full set — pick which four to display via the `mappings:` block in your `services.yaml`.

## Homepage `services.yaml` Examples

### Garage summary tile

```yaml
- MyGarage:
    icon: mdi-car
    href: https://mygarage.example.com
    container: mygarage
    description: Vehicle maintenance
    widget:
      type: customapi
      url: http://mygarage:8000/api/widget/summary
      headers:
        X-API-Key: "{{HOMEPAGE_FILE_MYGARAGE_KEY}}"
      mappings:
        - field: total_vehicles
          label: Vehicles
        - field: total_overdue_maintenance
          label: Overdue
        - field: total_upcoming_maintenance
          label: Upcoming
        - field: total_fuel_records
          label: Fill-ups
```

### Per-vehicle tile

```yaml
- "2023 Civic":
    icon: mdi-car-hatchback
    href: https://mygarage.example.com/vehicles/1HGCM82633A004352
    widget:
      type: customapi
      url: http://mygarage:8000/api/widget/vehicle/1HGCM82633A004352
      headers:
        X-API-Key: "{{HOMEPAGE_FILE_MYGARAGE_KEY}}"
      mappings:
        - field: odometer
          label: Miles
          format: number
        - field: recent_mpg
          label: MPG
        - field: overdue_maintenance
          label: Overdue
        - field: upcoming_maintenance
          label: Upcoming
```

## Available Fields

**Summary** (`/api/widget/summary`):
`total_vehicles`, `active_vehicles`, `archived_vehicles`, `total_overdue_maintenance`, `total_upcoming_maintenance`, `total_service_records`, `total_fuel_records`, `total_documents`, `total_notes`, `total_photos`

**Per vehicle** (`/api/widget/vehicle/{vin}`):
`label`, `year`, `make`, `model`, `odometer`, `odometer_date`, `recent_mpg`, `average_mpg`, `upcoming_maintenance`, `overdue_maintenance`, `service_records`, `fuel_records`, `last_service_date`, `last_fuel_date`, `documents`, `notes`, `photos`

MPG uses the same full-tank pairwise logic as the in-app dashboard. `recent_mpg` is the average of your last 3 full-tank fill-ups; `average_mpg` is bounded to the last 10 to keep polled widgets fast.

## Troubleshooting

- **401 Unauthorized** — key missing, wrong, revoked, or auth mode is `none`.
- **404 Not Found** on a per-vehicle tile — the VIN isn't in your key's scope, or the vehicle was transferred away, or it's archived with "Hide from garage" enabled.
- **429 Too Many Requests** — exceeded 60 requests/minute for this key. Homepage polls every 60 seconds by default, so this normally only trips if multiple dashboards share one key.
- **Widget keys section is disabled/greyed out** — auth mode is `none`. Switch it to `local` or `oidc` in the system settings.
