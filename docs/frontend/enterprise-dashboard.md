# Enterprise Dashboard

Desktop-first management application for tenant admins and warehouse managers, and for inspectors in M2.
The general conventions are in [README.md](README.md). Roles and permissions are in
[access-control.md](../domain/access-control.md).

## 1. Navigation

```
Overview · Shipments · Lots · Inventory · Catalog (Products, Locations) · Alerts · Users* · Settings
                                                                          * ADMIN only
```

A global header shows:

- the tenant name;
- the user menu (profile, language, logout);
- the real-time connection indicator;
- the alert bell with the count of open breaches and open excursion warnings.

## 2. Screens

The "Stories" column refers to [roadmap.md](../roadmap.md). Endpoints are relative to `/api/v1`, and
`telemetry/…` endpoints are served by the telemetry service.

### 2.1 Public screens

| Route | Purpose | Endpoints | Stories |
| --- | --- | --- | --- |
| `/login` | Email and password sign-in through the BFF | `POST /bff/session/login` | EP1-US06 |
| `/register` | Tenant registration, 3 steps: company (tax code, legal name, code, GCP), headquarters location (GLN, address, map pin, geo-fence radius), first admin | `POST /tenants` | EP1-US06 |

### 2.2 Operations (M1)

| Route | Purpose | Endpoints | Roles | Stories |
| --- | --- | --- | --- | --- |
| `/` | Overview: shipment counts by status, open breaches, open warnings, recent recalls, live alert feed; forecast quality of the last 7 days (precision, recall, median lead time) | `GET /shipments/summary`, `GET telemetry/incidents/summary`, `GET telemetry/incidents?state=open`, `GET telemetry/warnings?state=open`, `GET telemetry/warnings/performance` | all | EP2-US10, EP3-US08, EP3-US12 |
| `/shipments` | List with filters (status, party, lot, SSCC search), cursor paging | `GET /shipments` | all | EP2-US10 |
| `/shipments/new` | Create a shipment: pick a lot and origin (with available balance), quantity, destination by GLN (directory lookup preview), optional carrier by tenant code, optional driver when the carrier is the own tenant | `GET /lots`, `GET /inventory`, `GET /directory/locations/{gln}`, `GET /directory/tenants/{code}`, `GET /users?role=DRIVER`, `POST /shipments` | ADMIN, WM | EP2-US10 |
| `/shipments/{id}` | Detail: header with status and SSCC, participants, assigned driver (`assigned_driver_name`), product and bounds, origin and destination, event timeline with hashes and a "Verify integrity" action, cold-chain chart with incidents and warnings (live when in transit; an open warning draws the trend to its predicted excursion time; the time the cargo door was open is shaded, for devices with a door sensor), map of the actual journey (§3), thermal exposure card (MKT, time and degree-minutes out of bounds, estimated expiration date, remaining shelf life, status), available actions for the caller's party | `GET /shipments/{id}`, `GET /shipments/{id}/events`, `GET /shipments/{id}/integrity`, `GET telemetry/shipments/{sscc}/readings`, `GET telemetry/shipments/{sscc}/incidents`, `GET telemetry/shipments/{sscc}/warnings`, `GET telemetry/shipments/{sscc}/thermal-exposure`, WebSocket `subscribe` | all participants | EP2-US10, EP3-US08, EP3-US12, EP3-US15 |
| ↳ action **Assign carrier** | Owner sets the carrier by tenant code | `POST /shipments/{id}/carrier` | ADMIN, WM (owner) | EP2-US10 |
| ↳ action **Assign driver** | Carrier picks one of its drivers | `POST /shipments/{id}/driver` | ADMIN, WM (carrier) | EP2-US10 |
| ↳ action **Issue pickup code** | Shows the 6-digit code in large type with a 15-minute countdown. It is shown only once and never stored in the browser. | `POST /shipments/{id}/pickup-code` | ADMIN, WM (owner) | EP2-US10 |
| ↳ action **Confirm delivery** | Consignee enters the SSCC or scans it with a USB scanner; the browser supplies the position | `POST /shipments/{id}/delivery` | ADMIN, WM (consignee) | EP2-US10 |
| ↳ action **Cancel** | Reason required; confirmation dialog | `POST /shipments/{id}/cancel` | ADMIN, WM (owner) | EP2-US10 |
| `/shipments/{id}/label` | Printable A6 logistic label: GS1-128 `(00)` SSCC, human-readable SSCC, product, lot, destination ([gs1-identifiers.md §3.1](../domain/gs1-identifiers.md#31-sscc-on-logistic-labels)) | `GET /shipments/{id}` | ADMIN, WM (owner) | EP2-US10 |
| `/lots` | List lots (filter by product and status) | `GET /lots` | ADMIN, WM | EP2-US10 |
| `/lots/new` | Commission a lot: product, lot number, dates, quantity, location | `GET /products`, `GET /locations`, `POST /lots` | ADMIN, WM | EP2-US10 |
| `/lots/{id}` | Lot detail: dates, status, balances by location, shipments of the lot. **Recall** action for the lot owner's admin (type the lot number, enter a reason). | `GET /lots/{id}`, `GET /inventory?lot_id=`, `GET /shipments?lot_id=`, `POST /lots/{id}/recall` | ADMIN, WM (recall: ADMIN) | EP2-US10 |
| `/inventory` | Balances by location and lot | `GET /inventory`, `GET /locations` | ADMIN, WM | EP2-US10 |
| `/catalog/products`, `/catalog/products/new`, `/catalog/products/{id}` | Product list, create, edit: GTIN (validated), name, description, temperature bounds, shelf-life Q10 (default 3.0), active flag | `GET/POST /products`, `GET/PATCH /products/{id}` | ADMIN, WM | EP2-US10 |
| `/catalog/locations`, `/catalog/locations/new`, `/catalog/locations/{id}` | Location list, create, edit with a map to pick coordinates and preview the geo-fence circle | `GET/POST /locations`, `GET/PATCH /locations/{id}` | ADMIN | EP2-US10 |
| `/alerts` | Breach incidents (open and resolved), excursion warnings (open and closed, with outcome and lead time), shelf-life alerts, and recall notifications, linked to shipments | `GET telemetry/incidents`, `GET telemetry/warnings`, `GET telemetry/shelf-life-alerts` | all | EP3-US08, EP3-US12, EP3-US15 |
| `/users`, `/users/new`, `/users/{id}` | User list, create, edit, deactivate | `GET/POST /users`, `GET/PATCH /users/{id}` | ADMIN | EP1-US06 |
| `/settings/tenant` | Tenant profile | `GET/PATCH /tenant` | ADMIN | EP1-US06 |
| `/settings/profile` | Own profile and password change | `GET /me`, `POST /me/password` | all | EP1-US06 |

### 2.3 Additions in M2

| Route or area | Purpose | Endpoints | Roles | Stories |
| --- | --- | --- | --- | --- |
| `/shipments/{id}` → Documents tab | Upload (drag and drop; PDF, PNG, or JPEG ≤ 25 MiB; document type), list with SHA-256 and CID, secure preview in a sandboxed viewer, download | `GET/POST /shipments/{id}/documents`, `GET /documents/{id}/content` | ADMIN, WM, INSPECTOR | EP4-US05 |
| `/shipments/{id}` → Participants | Add an inspector tenant | `POST /shipments/{id}/participants` | ADMIN (owner) | EP4-US05 |
| Anchoring badges | Per event and incident: `PENDING` or `ANCHORED`, with a link to the transaction | `GET /proofs/status` | all | EP6-US04 |
| `/lots/{id}` → Labels tab | Issue a label series (count) and print a QR sheet (A4 grid) with Digital Link URIs | `GET/POST /lots/{id}/label-series`, `GET /lots/{id}/label-series/{series_id}/labels` | ADMIN, WM (lot owner) | EP6-US04 |

## 3. Behavior

- **Real-time:**
  - `cold_chain.breach_confirmed` raises a toast and increments the bell.
  - `cold_chain.warning_issued` raises an amber toast ("8 °C expected in 4 min, rising 0.6 °C/min", with the advice
    to close the door when `door_open` is true and to check the reefer otherwise) and increments the bell; `cold_chain.warning_closed` removes the warning.
  - `cold_chain.shelf_life_reduced` raises a toast with the estimated expiration date. Alerts listed by
    `GET telemetry/shelf-life-alerts` and received live share the `event_id`.
  - `shipment.recalled` opens a **blocking modal** (red) listing the affected shipment. It stays until
    acknowledged, and the acknowledgement is remembered in memory for the session.
  - Every event invalidates the related queries.
- **Positions:** actions that need a position request browser geolocation. If the position is
  unavailable, the action is blocked with an explanation. The API decides the geo-fence result, and the UI
  shows `distance_meters` and `allowed_meters` from `OUTSIDE_GEOFENCE`.
- **Label printing:** labels are rendered client-side with bwip-js into print-specific CSS pages. Nothing
  is sent to third-party services.
- **Maps:** Leaflet with OpenStreetMap tiles (attribution shown).
  - Location forms use a map to pick coordinates and preview the geo-fence.
  - Shipment detail draws the journey from the positions in the readings: the route so far, the stretches where the
    cargo was out of bounds, the facilities, and the latest position, with the distance covered and the distance left
    to the destination. It follows live readings.
