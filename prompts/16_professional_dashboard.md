# Page 16 — Professional Dashboard (Home)

**Portal**: Service Professional App  
**Assigned To**: Biruh Alemayehu  
**Priority**: High

---

## Prompt for UI/UX Designer AI

Design the **professional dashboard / home page** for the FixMate professional app. This is the main screen a verified service professional sees when they open the app. It provides an at-a-glance view of their business: today's schedule, incoming requests, earnings, and performance.

### Top Section — Greeting & Status
- **Greeting**: "Good morning, Abebe" (time-aware, with worker's first name).
- **Online/Offline toggle** (top-right): A prominent switch that controls whether the professional is visible to customers and can receive new requests.
  - **Online**: Green toggle, "You're Online" label, green status dot.
  - **Offline**: Grey toggle, "You're Offline" label, grey status dot.
  - Toggling off shows a confirmation: "Going offline? You won't receive new requests."
- **Profile avatar** (top-right corner, small, tappable to profile).
- **Notification bell** (next to avatar, with unread badge).

### Earnings Overview Card
- A **prominent card** (full-width, teal gradient background, white text):
  - **"Today's Earnings"**: "1,250 ETB" (bold, 28sp).
  - **"This Week"**: "4,800 ETB" (14sp, below today's).
  - **"This Month"**: "18,500 ETB" (14sp).
  - Small **trend arrow** (↑ or ↓) with percentage: "↑ 12% from last week" (green).
  - A **"View Details"** text link (white, underlined) navigating to full earnings page.

### Today's Schedule Section
- **Section title**: "Today's Schedule" / "የዛሬ መርሐ ግብር" with date (e.g., "May 6, 2026").
- **Timeline view** showing today's booked jobs as cards on a vertical timeline:
  - **Time marker** (left side): "10:00 AM"
  - **Job card** (right side): Customer name, service type, location, status.
    - Status indicators: "Upcoming" (grey), "In 30 min" (amber, pulsing), "In Progress" (teal), "Completed" (green checkmark).
  - If the next job is soon, highlight it with a border glow or elevated card.
- If no jobs today: "No bookings today. Turn on your availability to receive requests!" with a CTA button.

### Incoming Requests Section
- **Section title**: "New Requests" with a badge count (e.g., "3 new").
- Horizontal scrollable request cards (urgency-sorted):
  - Each card (~160px wide):
    - Customer name (abbreviated for privacy, e.g., "Chera M.").
    - Service type (bold): "Electrical Wiring".
    - Date/time: "Tomorrow, 10 AM".
    - Location distance: "📍 1.5 km".
    - Estimated pay: "450 ETB" (bold, teal).
    - Two buttons: **"Accept"** (green, filled) + **"Decline"** (grey, outlined).
  - Auto-expire indicator: "Expires in 28 min" (red text with countdown).
- Tapping a card opens the full job request detail.

### Performance Summary Section
- **Section title**: "Your Performance" / "የእርስዎ አፈጻጸም".
- **4 metric cards** in a 2×2 grid:
  1. ⭐ **Rating**: "4.8 / 5.0" with star icon.
  2. 📋 **Jobs Completed**: "152" (this month: "+18").
  3. ✅ **Completion Rate**: "98%" with green text.
  4. ⏱️ **Response Time**: "~8 min avg" (time to accept/decline requests).
- Each card: White background, rounded, subtle shadow, icon + large number + label.

### Quick Actions Row
- A row of **4 circular action buttons** below performance:
  1. 📅 **Schedule** — manage availability.
  2. 💰 **Earnings** — view payment history.
  3. 👤 **Profile** — edit professional profile.
  4. 📞 **Support** — get help.

### Bottom Navigation Bar (Professional App)
- **5 tabs**:
  1. 🏠 **Home** (active)
  2. 📋 **Jobs** (incoming + active)
  3. 📅 **Schedule**
  4. 💰 **Earnings**
  5. 👤 **Profile**

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Online/offline toggle**: Must be very prominent — it directly affects whether the professional gets work.
- **Real-time updates**: Request cards should appear in real-time with a slide-in animation and optional sound/vibration.
- **Color scheme**: Same FixMate palette but with slightly more "professional" feel — less playful illustrations, more data-focused.
- **Loading states**: Skeleton screens for earnings and schedule data.

### Deliverables
- Professional dashboard — with active jobs and requests (1 frame)
- Professional dashboard — offline state (1 frame)
- Professional dashboard — empty/no jobs state (1 frame)
- Incoming request card — expanded detail (1 frame)
