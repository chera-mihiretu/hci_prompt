# Page 32 — Content Management (Categories, Pricing)

**Portal**: Admin Dashboard (Web)  
**Assigned To**: Chera Mihiretu  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **content management page** for the FixMate admin dashboard. This page allows admins to manage the platform's service categories, subcategories, pricing guidelines, and other configurable content.

### Page Header
- **Title**: "Content Management" (24sp, bold).
- **Subtitle**: "Manage service categories, pricing, and platform content".

### Tab Switcher
- **"Service Categories"**, **"Pricing Guidelines"**, **"Promotional Banners"**, **"FAQ Management"**.

### Service Categories Tab

#### Category Table
- Data table listing all service categories:
  | # | Icon | Category Name | Subcategories | Active Professionals | Status | Actions |
  |---|---|---|---|---|---|---|
  | 1 | ⚡ | Electrical Services | 5 subcategories | 42 | Active ✅ | Edit · Disable |
  | 2 | 🔧 | Plumbing | 4 subcategories | 31 | Active ✅ | Edit · Disable |

- **"Add New Category"** button (top-right, teal).

#### Category Edit Modal
- When "Edit" is clicked, open a modal:
  - **Category name** (English + Amharic inputs side by side).
  - **Icon selector**: Grid of available icons or upload custom icon.
  - **Description** (English + Amharic).
  - **Subcategories** (editable list):
    - Each subcategory: Name (EN + AM) + estimated price range + estimated duration.
    - "Add Subcategory" button.
    - Drag-to-reorder handle on each item.
    - Delete icon on each item (with confirmation).
  - **Status toggle**: Active / Disabled.
  - **"Save Changes"** button.

### Pricing Guidelines Tab
- A table of **recommended pricing ranges** for each service:
  | Category | Service | Min Price (ETB) | Max Price (ETB) | Avg Duration | Last Updated |
  |---|---|---|---|---|---|
  | Electrical | Wiring (per room) | 350 | 600 | 2 hours | May 1, 2026 |
  | Electrical | Light Fixture | 150 | 300 | 1 hour | May 1, 2026 |

- Editable inline: Click a price cell to edit directly.
- **"Bulk Update"** button: Upload a CSV with updated pricing.
- **"Publish Changes"** button: Saves and pushes updated guidelines to the app.
- Note: These are guidelines, not enforced prices. Professionals can set their own rates.

### Promotional Banners Tab
- Manage the promotional banners shown on the customer app's home screen.
- **Banner list** (cards):
  - Each card shows: Banner image preview, title, target (link/page), active dates, status (Live / Scheduled / Expired).
  - **"Create New Banner"** button.
  - **Banner editor**: Image upload (recommended size: 360×160px), title, description, link/action, start date, end date, target audience (all / new users / returning users).
  - Drag-to-reorder for banner carousel order.

### FAQ Management Tab
- CRUD interface for FAQ items (same FAQs shown in the customer and professional help pages).
- **FAQ list**: Sortable, grouped by category.
- Each item: Question (EN + AM), Answer (EN + AM), category, order, status (Published / Draft).
- **Rich text editor** for answers (bold, links, lists).
- Drag-to-reorder within categories.

### Design Specifications
- **Screen size**: 1440×900px (desktop).
- **Bilingual editing**: All text content should have side-by-side English and Amharic input fields. Use language flag indicators (🇬🇧 / 🇪🇹).
- **Content preview**: "Preview" button on each section to see how it looks in the customer/professional app.
- **Version history**: Track changes with "Last edited by [Admin] on [Date]" labels. Option to revert to previous versions.
- **Drag-and-drop**: For reordering categories, subcategories, banners, and FAQ items.

### Deliverables
- Service categories management table (1 frame)
- Category edit modal with subcategories (1 frame)
- Pricing guidelines table — inline editing (1 frame)
- Promotional banner management (1 frame)
- FAQ management interface (1 frame)
