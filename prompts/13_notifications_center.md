# Page 13 — Notifications Center

**Portal**: Customer App  
**Assigned To**: Nahom Sisay  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **notifications center page** for the FixMate customer app. This page is accessible by tapping the bell icon on the home screen. It displays all system notifications, booking updates, and promotional messages.

### Top Bar
- **Back arrow** (top-left).
- **Page title**: "Notifications" / "ማሳወቂያዎች".
- **"Mark All Read"** text button (top-right, teal, only visible when unread notifications exist).

### Notification List
- Vertical list of notification items, sorted by most recent first.
- **Grouping**: Group by time — "Today", "Yesterday", "This Week", "Earlier" with sticky section headers.
- Each notification item (~80px height):
  - **Left**: Icon (32px, in a colored circular background) — varies by type:
    - 📋 Booking update: Teal circle
    - ⭐ Rating reminder: Amber circle
    - 💬 Message: Blue circle
    - 📢 Promotion: Purple circle
    - ⚠️ System alert: Red circle
  - **Center**:
    - **Title** (14sp, bold for unread, regular for read): e.g., "Booking Confirmed!"
    - **Body** (12sp, grey, max 2 lines): "Abebe Kebede has confirmed your booking for May 12 at 10:00 AM."
    - **Time** (12sp, light grey): "2 hours ago" or "May 5, 8:30 PM".
  - **Right**: Blue unread dot (8px) for unread notifications.
  - **Unread state**: Slightly tinted background (light teal #F0FAFA).
  - **Read state**: White background.

### Notification Types & Examples
1. **Booking Updates**: "Your booking has been confirmed", "Professional is on the way", "Service completed — rate your experience".
2. **Rating Reminders**: "Don't forget to rate Abebe! Your feedback helps others."
3. **Messages**: "New message from Abebe Kebede" (tapping opens the chat).
4. **Promotions**: "First-time discount! Get 20% off your next booking."
5. **System Alerts**: "Profile update required", "New payment method available".

### Swipe Actions
- **Swipe left** on a notification: Reveals a red "Delete" button.
- **Swipe right** on an unread notification: Marks as read (brief green flash feedback).
- Tapping the notification navigates to the relevant page (booking detail, chat, promotion page, etc.).

### Empty State
- If no notifications: Illustration of a quiet bell.
- "All caught up!" (18sp, bold).
- "You'll receive notifications about your bookings, messages, and special offers." (14sp, grey).

### Notification Preferences Link
- At the bottom of the list: "⚙️ Manage notification preferences" — navigates to settings.

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Item spacing**: No gap between items (continuous list), with 1px dividers (#F0F0F0).
- **Badge syncing**: The bell icon badge on the home screen should reflect the unread count shown here.
- **Real-time**: New notifications should appear at the top with a slide-down animation.

### Deliverables
- Notifications list — mixed types with unread items (1 frame)
- Empty state (1 frame)
- Swipe action states (1 frame)
