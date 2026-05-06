# Page 06 — Worker Profile Detail

**Portal**: Customer App  
**Assigned To**: Chera Mihiretu  
**Priority**: High (conversion-critical page)

---

## Prompt for UI/UX Designer AI

Design the **worker profile detail page** for FixMate. This is the page a customer sees after tapping on a worker from the listing. It must build enough trust and provide enough information for the customer to confidently tap "Book Now." This is the most conversion-critical page in the customer flow.

### Hero Section (Top)
- **Cover area** (top 200px): A gradient overlay (dark teal to transparent) over a blurred, zoomed-in version of the worker's photo, or a subtle pattern background.
- **Profile photo**: Large circular avatar (96px), positioned overlapping the cover area and the content below (half in cover, half below). White border (3px). Green verification badge (shield icon, 24px) at the bottom-right of the photo.
- **Name** (bold, 22sp): e.g., "Abebe Kebede".
- **Title / Skill** (16sp, grey): e.g., "Certified Electrician · 5 yrs experience".
- **Location** (14sp, grey): "📍 Adama, Ethiopia · 2.3 km from you".
- **Online status**: Green dot + "Available now" OR grey dot + "Last active 2 hours ago".
- **Quick stats row** (horizontal, centered, 3 items separated by vertical dividers):
  - ⭐ **4.8** — "Rating"
  - 📋 **152** — "Jobs Done"
  - 👍 **98%** — "Completion Rate"

### Action Buttons (Sticky Section)
- Two buttons side by side below the hero:
  - **"Book Now"** — Full-width primary button (amber #F5A623, white text, bold, 16sp, rounded 12px).
  - **"Message"** — Secondary outlined button (teal border, teal text, chat bubble icon).
- **Phone call icon** button (circular, teal, right side) — tapping initiates a direct call.
- This section should become **sticky at the bottom** when the user scrolls past it.

### Verification & Trust Section
- **"Verified Professional"** card (light green background #E8F5E9, green border-left):
  - Shield icon + "Identity Verified by FixMate" (bold).
  - Sub-items (12sp, grey, with checkmark icons):
    - ✅ Government ID verified
    - ✅ Skills assessment passed
    - ✅ Background check completed
  - "Verified on: January 15, 2026" (small text).

### About Section
- **Section title**: "About" / "ስለ" (bold, 18sp).
- **Bio text** (14sp, regular, max 4 lines with "Read More" expansion):
  - Example: "I am a certified electrician with 5 years of experience in residential and commercial electrical work. I specialize in wiring, circuit breaker installation, and lighting solutions. I take pride in delivering clean, safe, and reliable work."
- **Skills tags** (horizontal wrap, pill-shaped chips): "Wiring", "Lighting", "Circuit Breakers", "Generators", "Solar Panels".
- **Languages spoken**: "Amharic, Oromiffa, English" (with small flag/language icons).

### Portfolio / Work Photos Section
- **Section title**: "My Work" / "ስራዎቼ" with a "See All" link.
- **Horizontal scrollable grid** of work photos (square thumbnails, 120×120px, rounded 8px).
- Tapping a photo opens a **lightbox gallery** with swipe navigation.
- If no photos: Placeholder text "No portfolio photos yet."

### Services & Pricing Section
- **Section title**: "Services & Pricing" / "አገልግሎቶች እና ዋጋ".
- A list of services the worker offers with estimated pricing:

  | Service | Estimated Price |
  |---|---|
  | Electrical Wiring (per room) | 350 – 600 ETB |
  | Light Fixture Installation | 150 – 300 ETB |
  | Circuit Breaker Repair | 200 – 450 ETB |
  | Generator Installation | 1,500 – 3,000 ETB |

- Each row: Service name (14sp) on the left, price range (14sp, bold, teal) on the right.
- Note below table (12sp, grey, italic): "Prices are estimates. Final pricing depends on job complexity."

### Availability Calendar Section
- **Section title**: "Availability" / "ተገኝነት".
- A **week-view calendar strip** showing the next 7 days.
- Each day shows: Day name (Mon, Tue...), date number, and availability status:
  - 🟢 Green dot = available (has open slots)
  - 🟡 Yellow dot = limited (1–2 slots left)
  - 🔴 Red dot = fully booked
  - ⚫ Grey = day off
- Tapping a green/yellow day shows available time slots below the calendar strip (e.g., "9:00 AM", "11:00 AM", "2:00 PM" as tappable chips).

### Ratings & Reviews Section
- **Section title**: "Reviews" / "ግምገማዎች" with overall rating prominently displayed.
- **Rating summary card**:
  - Large "4.8" (40sp, bold, teal) with a star icon.
  - "Based on 47 reviews" (14sp, grey).
  - **Rating breakdown** bar chart (5 horizontal bars for 5-star to 1-star, showing percentage fill).
- **Individual reviews** (vertical list, show 3 initially with "Show More" button):
  - Reviewer's avatar (small, 32px), name, and date.
  - Star rating (inline, amber).
  - Review text (14sp, max 3 lines with "Read More").
  - Optional: Photo(s) attached to the review (small thumbnails).
  - **Helpful** button: "Was this helpful?" with thumbs-up count.
- **Filter reviews** by: "Most Recent", "Highest Rated", "Lowest Rated", "With Photos".

### Similar Professionals Section
- **Section title**: "Similar Professionals" with "See All" link.
- Horizontal scrollable list of 3–5 worker mini-cards (same format as the home screen's "Top Rated" cards).

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable (long page).
- **Section spacing**: 24px between sections, with subtle dividers (#F0F0F0, 1px).
- **Sticky bottom bar**: When user scrolls past action buttons, show a compact sticky bar at the bottom with "Book Now" and "Message" buttons.
- **Share button**: In the top-right of the app bar — allows sharing the worker's profile link.
- **Report button**: Three-dot menu (top-right) with "Report this professional" option.
- **Back navigation**: Arrow top-left, always visible.

### Deliverables
- Worker profile — full page (1 long scrollable frame or split into 2–3 connected frames)
- Review lightbox / expanded review (1 frame)
- Photo gallery lightbox (1 frame)
- Availability time slot selection state (1 frame)
- Sticky bottom bar state (1 frame)
