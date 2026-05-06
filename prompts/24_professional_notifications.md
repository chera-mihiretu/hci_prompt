# Page 24 — Professional Notifications

**Portal**: Service Professional App  
**Assigned To**: Siham Kasim  
**Priority**: Low

---

## Prompt for UI/UX Designer AI

Design the **notifications page** for the FixMate professional app. This page is similar to the customer notifications center but tailored to professional-specific notification types (job requests, earnings, reviews, etc.).

### Top Bar
- **Back arrow** (top-left).
- **Page title**: "Notifications" / "ማሳወቂያዎች".
- **"Mark All Read"** (top-right, teal text link).

### Notification Types (Professional-Specific)
1. **New Job Request** (blue icon, briefcase): "New request: Electrical Wiring from Chera M. — Respond within 30 min."
2. **Job Confirmed** (green icon, checkmark): "Booking confirmed for May 12 at 10:00 AM."
3. **Job Reminder** (amber icon, bell): "Reminder: You have a job in 1 hour — Electrical Wiring for Chera M."
4. **Payment Received** (green icon, coin): "Payment of 450 ETB has been processed."
5. **New Review** (amber icon, star): "Chera M. left you a 5-star review! ⭐"
6. **Profile Update** (teal icon, person): "Your profile was viewed 15 times this week."
7. **Verification Update** (green/amber icon, shield): "Your ID verification is complete!" or "Additional documents required."
8. **System Announcement** (grey icon, megaphone): "FixMate update: New service categories now available."

### Notification Design
- Same layout structure as the customer notifications (see Page 13):
  - Grouped by "Today", "Yesterday", "Earlier".
  - Unread: Tinted background + blue dot.
  - Swipe-to-delete, swipe-to-read.
  - Tappable to navigate to relevant page.

### Priority Notifications
- **Job requests** and **job reminders** should have a **higher visual priority**:
  - Amber left-border.
  - "ACTION REQUIRED" label (small, red, uppercase) for items needing immediate response.
  - These should always appear at the top of the "Today" group, regardless of time.

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Real-time**: New notifications slide in from the top.
- **Sound settings**: Link to notification sound/vibration preferences at bottom of the page.
- **Critical alerts**: Job requests that are about to expire (< 5 min) should have a red pulsing indicator.

### Deliverables
- Professional notifications — mixed types (1 frame)
- Priority notification with action required (1 frame)
- Empty state (1 frame)
