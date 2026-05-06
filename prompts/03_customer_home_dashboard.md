# Page 03 — Customer Home / Dashboard

**Portal**: Customer App  
**Assigned To**: Eliyas Siyum  
**Priority**: High (main landing page)

---

## Prompt for UI/UX Designer AI

Design the **main home screen / dashboard** for the FixMate customer app. This is the central hub users see every time they open the app after onboarding. It must feel welcoming, immediately useful, and guide users toward their primary action: finding and booking a service professional.

### Top Section — Greeting & Location
- **Personalized greeting**: "Good morning, Chera" (time-aware: morning/afternoon/evening) with a small hand-wave emoji or icon.
- **Location indicator** (left-aligned, below greeting): Pin icon + "Adama, Ethiopia" with a dropdown chevron to change location.
- **Notification bell icon** (top-right corner) with a red badge showing unread count (e.g., "3").
- **Profile avatar** (top-right, next to bell) — circular, small (36px), tappable to navigate to profile/settings.

### Search Bar
- Prominent search bar below the greeting area.
- Placeholder text: "What do you need fixed?" / "ምን ማስተካከል ይፈልጋሉ?"
- Search icon (left), microphone icon for voice search (right) — important for users with limited literacy.
- On tap, expand into a full-screen search with recent searches and popular suggestions.
- Rounded corners (24px radius), light grey (#F0F0F0) background, subtle shadow.

### Service Categories Section
- Section title: "Services" / "አገልግሎቶች" (left-aligned, bold, 18sp).
- **Horizontal scrollable grid** (2 rows × scrollable) or a **2×3 grid** of category cards:
  1. ⚡ **Electrical** — icon of a lightning bolt or light bulb
  2. 🔧 **Plumbing** — icon of a wrench or faucet
  3. 🎨 **Painting** — icon of a paint roller or brush
  4. 📡 **Dish/Satellite Installation** — icon of a satellite dish
  5. 🏠 **General Maintenance** — icon of a house with a gear
  6. ➕ **More** — "See all" link to full category listing
- Each card: 100×100px, rounded (12px), white background, subtle shadow, colored icon at center, category name below icon (12sp).
- Tapping a category navigates to the worker listing filtered by that category.

### Active Booking Banner (Conditional)
- If the user has an active/upcoming booking, show a **dismissible card** at the top of the content area (below search, above categories).
- Card shows: Worker name, service type, date/time, and a status indicator (e.g., "Confirmed — Tomorrow at 10:00 AM").
- A **"View Details"** text button on the card.
- Background: light teal tint (#E0F2F1), left border accent in deep teal.

### Top Rated Professionals Section
- Section title: "Top Rated Near You" with a **"See All"** text link (right-aligned).
- **Horizontal scrollable list** of professional cards (card width: ~160px).
- Each card shows:
  - Professional's photo (circular, 48px, with a green verification badge overlay).
  - Name (bold, 14sp, 1 line, ellipsis overflow).
  - Primary skill (e.g., "Electrician", 12sp, grey).
  - Star rating (e.g., ★ 4.8) and review count (e.g., "(52 reviews)").
  - **"Book"** mini-button (amber, small pill shape).
- Card: White background, rounded (12px), subtle shadow, 8px padding.

### Recent Activity / Booking History Preview
- Section title: "Recent Activity" with "See All" link.
- Show 2–3 recent booking summaries as compact list items.
- Each item: Worker avatar (small), service type, date, and status (Completed ✓ / Cancelled ✗).
- Tapping navigates to the full booking detail.

### Promotional Banner (Optional)
- A **carousel banner** (auto-rotating, with dot indicators) for promotions, tips, or announcements.
- Example: "First booking? Get 20% off!" or "New: Dish Installation now available."
- Full-width, rounded (12px), 160px height, with a gradient overlay for text readability.

### Bottom Navigation Bar
- Fixed bottom navigation with **5 tabs**:
  1. 🏠 **Home** (active state: filled icon, teal)
  2. 🔍 **Search** / **Explore**
  3. 📋 **Bookings** (with badge for active bookings)
  4. 💬 **Messages** (with badge for unread)
  5. 👤 **Profile**
- Active tab: teal icon + teal label. Inactive: grey icon + grey label.
- Bar: White background, top border (1px, #E0E0E0), slight shadow upward.

### Design Specifications
- **Screen size**: 360×800px (scrollable vertically).
- **Spacing**: 16px horizontal margins, 24px vertical spacing between sections, 8px between cards.
- **Pull-to-refresh**: Standard pull-to-refresh gesture to update bookings and recommendations.
- **Empty states**: If no recent activity, show a friendly illustration with "No bookings yet — find your first professional!" and a CTA button.
- **Loading skeleton**: Show shimmer/skeleton screens while data loads (grey placeholder blocks mimicking the layout).

### Deliverables
- Home screen — default state (1 frame)
- Home screen — with active booking banner (1 frame)
- Home screen — empty state / new user (1 frame)
- Search expanded view (1 frame)
- Loading skeleton state (1 frame)
