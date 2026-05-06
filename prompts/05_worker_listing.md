# Page 05 — Worker Listing (Filtered by Category)

**Portal**: Customer App  
**Assigned To**: Chera Mihiretu  
**Priority**: High (core discovery flow)

---

## Prompt for UI/UX Designer AI

Design the **worker listing page** for FixMate. This page shows all available service professionals filtered by a specific service category (e.g., "Electricians"). It is the primary discovery interface where customers compare workers before selecting one to book.

### Top Bar
- **Back arrow** (top-left) to return to the category listing or home.
- **Page title**: Dynamic — shows the selected category (e.g., "Electricians" / "ኤሌክትሪሻኖች").
- **Filter icon** (top-right, funnel shape) to open the filter bottom sheet.
- **Map toggle icon** (top-right, next to filter) to switch between list view and map view.

### Filter & Sort Bar (Below Top Bar)
- A horizontally scrollable row of **filter chips**:
  - **"Sort by"** dropdown chip: Options — "Top Rated", "Nearest", "Price: Low to High", "Price: High to Low", "Most Reviews".
  - **"Availability"** chip: "Available Today", "Available This Week", "Any Time".
  - **"Price Range"** chip: Slider or preset ranges (e.g., "Under 500 ETB", "500–1000 ETB", "1000+ ETB").
  - **"Rating"** chip: "4+ Stars", "3+ Stars", "Any".
  - **"Verified Only"** toggle chip (default ON, green checkmark).
- Active filters: Filled chip with a close (×) icon to remove. Show a "Clear All" text button when 2+ filters are active.

### Worker Cards (Main Content)
- **Vertical list** of worker cards, each card representing one professional.
- Card layout (full-width, ~120px height, horizontal arrangement):

  **Left section (20%)**:
  - Professional's photo (circular, 56px diameter).
  - Green verification badge (small shield icon, overlaid bottom-right of photo).
  - Online/offline indicator dot (green = available now, grey = offline).

  **Middle section (55%)**:
  - **Name** (bold, 16sp, 1 line): e.g., "Abebe Kebede".
  - **Primary skill + experience** (14sp, grey): e.g., "Electrician · 5 yrs experience".
  - **Rating row**: ★ 4.8 (amber star icon + number) · "(47 reviews)" in grey.
  - **Location & distance** (12sp, grey): "📍 Adama, 2.3 km away".
  - **Availability tag** (12sp): Green tag "Available Today" or grey tag "Next: Mon, May 12".

  **Right section (25%)**:
  - **Price estimate** (bold, 16sp, teal): "From 350 ETB".
  - **"View Profile"** small button (outlined, teal, 12sp) OR just make the entire card tappable.
  - **Favorite/heart icon** (top-right of right section, outline by default, filled red when saved).

### Card Interaction
- Tapping the card navigates to the **Worker Profile Detail** page.
- Long-press shows a quick-action menu: "View Profile", "Book Now", "Save to Favorites".
- Subtle elevation increase on press (shadow deepens).

### Map View (Toggle)
- When map toggle is activated, show a **map** (Google Maps or OpenStreetMap) filling the top 60% of the screen.
- Worker locations shown as **custom pins** (circular photo thumbnail with a small teal pointer below).
- Bottom 40%: A horizontally scrollable card carousel showing worker summary cards (synced with map — tapping a pin scrolls to the matching card and vice versa).
- Cluster markers when zoomed out (show count, e.g., "12 workers").

### Results Summary
- Below filters, above cards: "**24 electricians** found near you" (bold count, regular text).
- If no results: Empty state illustration — a friendly character with a magnifying glass. Text: "No professionals found matching your filters. Try adjusting your filters or searching a different category." Button: "Clear Filters".

### Infinite Scroll / Pagination
- Load 10 workers initially, then lazy-load 10 more on scroll.
- Show a loading spinner at the bottom when fetching more.
- When all results are loaded: "You've seen all results" with a subtle divider.

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Card spacing**: 8px vertical gap between cards, 16px horizontal margins.
- **Card style**: White background, rounded (12px), 1px border (#E8E8E8), subtle shadow.
- **Filter chips**: Height 36px, rounded-full, border 1px #D0D0D0, active state filled teal with white text.
- **Pull-to-refresh**: Supported to refresh the list.
- **Skeleton loading**: Show 3 skeleton cards while data loads (grey shimmer effect).

### Deliverables
- Worker listing — list view (1 frame)
- Worker listing — with active filters (1 frame)
- Worker listing — map view (1 frame)
- Empty state / no results (1 frame)
- Loading skeleton (1 frame)
- Filter bottom sheet expanded (1 frame)
