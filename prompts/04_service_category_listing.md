# Page 04 — Service Category Listing

**Portal**: Customer App  
**Assigned To**: Eliyas Siyum  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **full service category listing page** for FixMate. This page is reached when a customer taps "More" or "See All" from the home screen's service categories section. It displays all available service categories with subcategories.

### Top Bar
- **Back arrow** (top-left) to return to the home screen.
- **Page title**: "All Services" / "ሁሉም አገልግሎቶች" (centered).
- **Search icon** (top-right) to filter categories by keyword.

### Category Grid
- Display all service categories in a **2-column grid** layout.
- Each category card (full-width of column, ~165px wide, ~140px tall):
  - **Colored icon** at center (48px, using category-specific color tint on background).
  - **Category name** below icon (bold, 14sp).
  - **Worker count** below name (e.g., "24 professionals", 12sp, grey).
  - **Background**: White with a subtle top-border or left-border in the category's accent color.
  - **Tap behavior**: Navigate to worker listing filtered by this category.

### Full Category List
1. ⚡ **Electrical Services** — Wiring, outlets, lighting, circuit breakers, generator installation.
2. 🔧 **Plumbing** — Pipe repair, faucet installation, water heater, drainage, toilet repair.
3. 🎨 **Painting** — Interior painting, exterior painting, wall texturing, waterproofing.
4. 📡 **Dish & Satellite** — Satellite dish installation, DSTV setup, antenna repair, cable routing.
5. 🏠 **General Maintenance** — Furniture repair, door/window fixing, lock replacement, shelving.
6. 🧹 **Cleaning Services** — Deep cleaning, post-construction cleanup, carpet cleaning.
7. 🌿 **Gardening & Landscaping** — Lawn care, tree trimming, garden setup, irrigation.
8. 🔒 **Security Systems** — CCTV installation, alarm systems, access control, intercom setup.
9. ❄️ **HVAC & Cooling** — AC installation, AC repair, ventilation, fan installation.
10. 🪟 **Glass & Aluminum** — Window installation, glass replacement, aluminum frames, shower doors.

### Subcategory Expansion
- When a category card is tapped, instead of immediately navigating away, **expand the card inline** to reveal 3–5 subcategories as tappable chips/tags.
- Example for "Electrical Services": chips for "Wiring", "Lighting", "Outlets", "Generator", "Circuit Breaker".
- Tapping a subcategory chip navigates to the worker listing filtered by that specific subcategory.
- Tapping the category name/icon area navigates to the full category (all subcategories).

### Popular / Featured Section
- At the top of the grid, before the full list, show a **"Popular Services"** horizontal row.
- 3–4 pill-shaped chips showing the most-booked services (e.g., "Electrical Wiring", "Pipe Repair", "Interior Painting").
- Each chip has a small icon + service name, tappable to navigate directly.

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Grid gap**: 12px between cards, 16px horizontal margins.
- **Card interaction**: Slight scale-down (0.97) on press, smooth transition.
- **Empty state**: If a category has no workers yet, show the card greyed out with "Coming Soon" overlay.
- **Animations**: Staggered fade-in of cards on page load (50ms delay between each card).

### Deliverables
- Full category listing page (1 frame)
- Category expanded with subcategories (1 frame)
- Search/filter active state (1 frame)
