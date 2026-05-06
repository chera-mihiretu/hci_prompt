# Page 22 — Schedule / Availability Management

**Portal**: Service Professional App  
**Assigned To**: Siham Kasim  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **schedule and availability management page** for the FixMate professional app. This page lets professionals manage their working hours, block off unavailable time, and view their upcoming job calendar. Accessible from the "Schedule" tab in the bottom navigation.

### Top Bar
- **Page title**: "My Schedule" / "የእኔ መርሐ ግብር".
- **"Set Availability"** button (top-right, small, outlined, teal).

### Calendar View
- A **monthly calendar** at the top (~280px height):
  - Standard monthly grid showing the current month with day numbers.
  - **Today**: Outlined circle (teal).
  - **Days with jobs**: Teal dot(s) below the date number (number of dots = number of jobs, max 3 dots).
  - **Blocked/unavailable days**: Greyed out with diagonal hatch pattern.
  - **Day off**: Grey background.
  - Navigation: Left/right arrows to change months.
  - Tapping a date scrolls the bottom section to that day's details.

### Weekly View Toggle
- A toggle below the calendar to switch between **Monthly** and **Weekly** views.
- **Weekly view**: Shows a 7-day horizontal strip with time slots (hour-by-hour timeline from 7 AM to 8 PM):
  - Booked slots: Teal blocks with job preview (customer name, service type).
  - Available slots: White/empty.
  - Blocked slots: Grey blocks.
  - Tapping a booked slot opens the job detail.
  - Tapping an available slot offers to block it or mark unavailable.

### Day Detail Section (Below Calendar)
- Shows the selected day's schedule as a **vertical timeline**:
  - Time slots listed from morning to evening.
  - Booked jobs appear as cards on the timeline:
    - Time: "10:00 AM – 12:00 PM"
    - Customer: "Chera M."
    - Service: "Electrical Wiring"
    - Location: "Adama, 2.3 km"
    - Status: "Confirmed" (green badge)
  - Available/open slots shown as empty gaps with a dashed border and "+ Add Block" button.
  - Blocked time shown as grey striped blocks with a reason (if provided): "Personal appointment".

### Set Availability (Bottom Sheet / Sub-Page)
- When "Set Availability" is tapped, show a configuration page:
  - **Default Weekly Hours**: A grid for each day of the week:
    - Day name + Toggle (on/off for working day).
    - If on: Start time picker + End time picker (e.g., "8:00 AM" – "6:00 PM").
    - "Copy to all days" shortcut button.
  - **Break Time**: Optional lunch break slot (e.g., 12:00 PM – 1:00 PM).
  - **Special Dates**: Block specific dates or set custom hours for holidays, etc.
    - "Add exception" button → Date picker + "Day Off" or "Custom Hours" option.
  - **"Save"** button (amber, full-width).

### Quick Actions
- **"Block Today"**: Quick button to mark the rest of today as unavailable.
- **"Block This Week"**: Mark the rest of the week as unavailable.
- These show confirmation dialogs: "Block all remaining slots for today? Existing bookings won't be affected."

### Design Specifications
- **Screen size**: 360×800px.
- **Calendar interaction**: Smooth horizontal swipe between months. Day selection with visual feedback.
- **Time picker**: Scroll-wheel style time picker (not a full dropdown) for quick selection.
- **Color coding**: Teal for booked/confirmed, amber for pending, grey for blocked, white for available.
- **Sync**: Calendar should sync with device calendar if permission is granted. Show a "Sync with Google Calendar" option in settings.

### Deliverables
- Schedule page — monthly view with jobs (1 frame)
- Schedule page — weekly view with time blocks (1 frame)
- Day detail — timeline with booked and available slots (1 frame)
- Set availability configuration page (1 frame)
- Block date confirmation dialog (1 frame)
