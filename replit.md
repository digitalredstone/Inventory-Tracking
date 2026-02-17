# Inventory Tracker

## Overview
Mobile-friendly QR/barcode inventory tracker with role-based access control. Users can add gear, generate printable QR code stickers, scan to rent/return items, and track stock in real time. Each physical unit of an item has its own unique QR code for individual tracking.

## Recent Changes
- 2026-02-17: Initial build with items, transactions, QR scanning, dashboard
- 2026-02-17: Added Replit Auth with role-based access (admin/user roles)
  - First user to sign in becomes admin automatically
  - Admins: full CRUD on items, user management, QR printing
  - Users: view inventory, scan to rent/return
- 2026-02-17: Dynamic categories & ownership types
  - Dedicated `categories` and `ownerships` tables with CRUD APIs
  - Settings page (admin-only) to manage categories and ownership types
  - Item forms (Add/Edit) use dynamic categories and ownership dropdown
  - Default seed: Equipment, Tools, Electronics, Furniture, Vehicles, Other (categories) + Company, Personal, Rented, Shared (ownerships)
  - Items page filter uses dynamic categories
  - ItemCard shows ownership info
  - BottomNav refactored: extracted NavLink component to fix hooks-in-loop issue; admin sees 7 nav items (includes Settings)
- 2026-02-17: Unit-based QR system (major architectural change)
  - Added `item_units` table: each physical unit has its own QR code, status (available/rented), unitLabel, rentedTo
  - Items auto-create N units when totalQuantity is set
  - Existing items migrated to unit-based system on startup
  - QR scanning now detects unit QR codes (UNIT-*) and shows unit details with status
  - TransactionDialog supports both unit-level (from scan) and bulk (from item card) transactions
  - PrintQrDialog redesigned: shows all units for an item, selectable, thermal printer-friendly labels (~50x30mm)
  - Dashboard shows totalUnits stat
  - Editing item totalQuantity creates/removes units as needed (can't reduce below rented count)

## Architecture
- **Frontend**: React + Vite + TailwindCSS + shadcn/ui
- **Backend**: Express.js + PostgreSQL (Drizzle ORM)
- **Auth**: Replit Auth (OpenID Connect) with session storage in PostgreSQL
- **QR**: html5-qrcode (scanning), qrcode (generation), react-to-print (printing)

## Data Model
- **items**: Parent item (name, category, ownership, totalQuantity, availableQuantity, location, qrCode)
- **item_units**: Individual physical units (itemId FK, qrCode, unitLabel, status: available/rented, rentedTo, rentedAt)
- **transactions**: Rental/return records (itemId, unitId nullable, action, userName, quantity, notes)
- **categories**: Dynamic category list
- **ownerships**: Dynamic ownership list
- **users/sessions**: Replit Auth with role field

## Project Structure
```
client/src/
  pages/         - Dashboard, Items, History, Scan, AdminUsers, Settings, Landing
  components/    - ItemCard, BottomNav, AddItemDialog, EditItemDialog, DeleteItemDialog, PrintQrDialog, TransactionDialog, QrScanner, StatCard
  hooks/         - use-auth, use-items (includes useUnitByQr, useUnitsForItem), use-dashboard, use-transactions, use-toast
  lib/           - queryClient, auth-utils, utils
shared/
  schema.ts      - Drizzle tables (items, itemUnits, transactions, categories, ownerships) + re-exports auth models
  models/auth.ts - Users and sessions tables with role field
  routes.ts      - API contract with Zod schemas
server/
  routes.ts      - Express API routes with role middleware (isAdmin), unit endpoints, category/ownership CRUD, migration logic
  storage.ts     - DatabaseStorage class with unit-aware CRUD operations
  db.ts          - Drizzle + pg pool
  replit_integrations/auth/ - Replit Auth module (do not modify)
```

## Key Patterns
- Role check: `user.role === "admin"` in frontend components
- Admin-only routes use `isAuthenticated, isAdmin` middleware chain
- Items list/dashboard are public (no auth required for viewing)
- Creating transactions requires authentication
- Creating/editing/deleting items requires admin role
- First registered user automatically gets admin role
- Unit QR codes start with "UNIT-", item QR codes start with "ITEM-"
- Scanning a unit QR shows the specific unit's status and allows direct rent/return
- Scanning an item QR falls back to item-level view
- syncItemQuantities() keeps item.availableQuantity in sync with unit statuses

## User Preferences
- Mobile-first design with bottom navigation
- Large touch targets for scanning
