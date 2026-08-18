# To-Let — Owner Portal (public marketplace)

Owner-managed classified listings on the public To-Let marketplace.

## 1. Purpose & Role
- Owner. Create/manage public listings (separate from private property registry). Public
  browse/search is unauthenticated (see below); **management requires an active subscription**
  (server-enforced on create). Max 10 images (5 MB each), contact-reveal throttled.

## 2. Routes
| Route | Screen | Auth |
|---|---|---|
| `/dashboard/to-let` | Owner's listings: grid, status, stats | owner |
| `/dashboard/to-let/new` | Create: location, price, facilities, images | owner |
| `/dashboard/to-let/:id` | Detail: images + contact actions | owner |
| `/to-let` `/to-let/:id` | Public browse/detail (separate public flow) | public |

## 3. Screen Flow

```mermaid
flowchart TD
    A["/dashboard/to-let"] --> B["GET /api/to-let/listings/?owner=me (paginated)"]
    B --> C["Grid: title, price, location, images count"]
    C --> D["+ New listing"]
    D --> E{"Subscription active?"}
    E -->|"no"| F["Blocked → subscription gate (server also enforces)"]
    E -->|"yes"| G["Form: category, location (division→district→area→sector),\nprice + price_type, room/seat, bathrooms, facilities, contact"]
    G --> H["Upload ≤10 images (5MB each, presigned PUT)"]
    H --> I["POST /api/to-let/listings/ (outbox)"]
    I -->|"201"| J["Detail view; gallery"]
    C --> K["Edit / add images → PATCH /api/to-let/listings/{id}/"]
```

## 4. State Matrix
| State | UI behavior | Data source |
|---|---|---|
| Loading | grid skeletons | Drift → API |
| Empty | "Post your first listing" CTA | — |
| Error | retry card | Failure mapper |
| Success | grid/detail | — |
| Offline | cached listings; create queued (subscription check deferred to sync) | Drift + outbox |

## 5. API Contract — Request & Response (all cases)

### 5.1 GET /api/to-let/listings/?page=1&search=&location=&price_range=

- **200 — Success** (`ToLetReadSerializer` — fields = model `__all__`, nested `category`, `images`, `property_owner`):
```json
{
  "count": 5, "next": null, "previous": null,
  "results": [{
    "id": 12, "category": { "id": 1, "name": "Apartment", "created_at": "...", "updated_at": "..." },
    "property_owner": { "id": 7, "full_name": "Sajid Karim" },
    "title": "3BHK in Dhanmondi", "price": "35000.00", "price_type": "monthly",
    "division": "Dhaka", "district": "Dhaka", "area": "Dhanmondi", "sector": "", "road": "",
    "house": "12", "latitude": "23.74…", "longitude": "90.37…",
    "gender": "any", "room_seat": 3, "bathroom": 2, "balcony": 1, "floor": 4,
    "facilities": { "electricity": true, "gas": true, "water": true, "wifi": false },
    "short_address": "…", "contact_number": "017…",
    "images": [{ "id": 55, "tolet": 12, "photo": "https://…", "created_at": "..." }],
    "created_at": "...", "updated_at": "..."
  }]
}
```
- **Public access**: list/retrieve open (no auth); `property_owner.phone` omitted on list (PII).

### 5.2 POST /api/to-let/listings/ (owner, active subscription required)

```http
POST /api/to-let/listings/
Content-Type: multipart/form-data
Authorization: Bearer <access>
{ "category": 1, "title": "3BHK in Dhanmondi", "price": "35000.00", "price_type": "monthly",
  "division": "Dhaka", "district": "Dhaka", "area": "Dhanmondi",
  "gender": "any", "room_seat": 3, "bathroom": 2, "balcony": 1, "floor": 4,
  "contact_number": "01712345678", "short_address": "…",
  "uploaded_images": [<file…>] }
```
- **201** → created listing (images bulk-created).
- **400 — No subscription** → `{"non_field_errors": ["You must have an active subscription to create to-let listings."]}`
- **400 — Role** → `{"non_field_errors": ["Only property owners are permitted to manage to-let listings."]}`
- **400 — Image limits** → `{"uploaded_images": ["Total images cannot exceed 10. Currently has 8 images."]}` / `["'x.jpg' exceeds the 5 MB per-image limit."]` / filename blocklist message.
- **400 — Field validators** → `price`/`room_seat`/`bathroom`/`balcony`/`floor` ≥ 0; `latitude` ∈ [-90, 90]; `longitude` ∈ [-180, 180]; `contact_number`/`short_address` required.
- **400 — Duplicate category** (categories only) → `{"name": "A category with this name already exists."}`
- Network → outbox (subscription re-checked by server at sync time — may be rejected → conflict banner).

### 5.3 GET /api/to-let/listings/{id}/ (public) + PATCH/DELETE (owner)

- **GET 200** → full object incl. `property_owner.phone` (retrieve exposes contact).
- **PATCH 200** → updated (`uploaded_images` appends, never deletes existing).
- **DELETE 204** → empty.

### 5.4 GET /api/to-let/areas/?division=&district= & POST /api/to-let/listings/{id}/contact/

- **GET 200** → `{"areas": ["Dhanmondi", "Uttara", …]}` (location dropdown data).
- **POST 200** → contact revealed (throttled endpoint); **429** → envelope → cooldown.

## 6. Offline & Sync
- Public listings cached 1 h (read-heavy, low churn). Owner writes queued; images online-only.
- Contact reveal online-only (throttled).

## 7. Push & Deep Links
- Public: `barimanage.com/app/to-let/:id` opens detail (auth not required).
- Owner: `/dashboard/to-let/:id` deep link.

## 8. Edge Cases & Validation
- Owner must have active subscription to create (server-authoritative; client pre-gates).
- Image filename blocklist is server-side — validate client-side too and show friendly copy.
- Update appends images; deleting images requires PATCH with `remove_image_ids`-style field
  (mirror UtilityBill pattern) if backend supports it — otherwise server-side only.