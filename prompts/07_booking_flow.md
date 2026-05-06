# Page 07 — Booking Flow (Multi-Step)

**Portal**: Customer App  
**Assigned To**: Chera Mihiretu  
**Priority**: High (core transaction flow)

---

## Prompt for UI/UX Designer AI

Design the **multi-step booking flow** for FixMate. This is the most critical user journey — it converts a browsing customer into a paying customer. The flow must be simple, transparent, and build confidence at every step. Design it as a **4-step wizard** with a progress indicator.

### Progress Indicator
- A **horizontal step indicator** at the top of every booking screen, below the app bar.
- 4 steps: ① Service → ② Schedule → ③ Details → ④ Review
- Active step: Filled teal circle with white number. Completed step: Teal circle with white checkmark. Upcoming: Grey outlined circle with grey number.
- Steps connected by a line (teal for completed segments, grey for upcoming).

### Step 1: Select Service
- **Header**: "What do you need?" / "ምን ያስፈልግዎታል?"
- Worker's mini-card at top (photo, name, rating — reminder of who they're booking).
- **Service category** (pre-selected if coming from a category filter, otherwise show a dropdown to pick).
- **Specific service selection**: Radio button list of the worker's offered services:
  - Each option shows: Service name, estimated price range, and estimated duration.
  - Example: ○ "Electrical Wiring (per room) — 350–600 ETB — ~2 hours"
  - Only one service can be selected per booking.
- **Add description** (optional): Multi-line text input for the customer to describe their problem.
  - Placeholder: "Describe your issue in detail (e.g., 'Two outlets in the bedroom stopped working after a power surge')..."
  - Character limit: 500 characters, with counter shown.
- **Add photos** (optional): Button to attach 1–4 photos of the issue (camera or gallery picker).
  - Show attached photos as small thumbnails with an × to remove.
- **"Next"** button at bottom (full-width, amber, disabled until a service is selected).

### Step 2: Choose Date & Time
- **Header**: "When do you need it?" / "መቼ ያስፈልግዎታል?"
- **Calendar view**: Monthly calendar showing the current month.
  - Days with worker availability: Normal text, tappable.
  - Days without availability: Greyed out, not tappable.
  - Today: Outlined circle. Selected day: Filled teal circle.
  - Past days: Greyed out.
  - Navigation arrows to go to next/previous month.
- **Time slot selection** (appears below calendar when a date is selected):
  - Available slots as tappable chips (e.g., "8:00 AM", "10:00 AM", "1:00 PM", "3:00 PM").
  - Available: White chip, teal border. Selected: Filled teal, white text. Unavailable: Grey, strikethrough.
  - Group by: "Morning (8–12)", "Afternoon (12–5)", "Evening (5–8)" with small section headers.
- **Urgency option**: A toggle or checkbox: "⚡ I need this urgently (within 24 hours)" — may incur a surcharge. If toggled, show a note: "Urgent requests may have a 15% surcharge."
- **"Next"** button (disabled until both date and time are selected).

### Step 3: Location & Contact Details
- **Header**: "Where is the job?" / "ስራው የት ነው?"
- **Address input**:
  - **Map picker**: An embedded mini-map (Google Maps / OpenStreetMap) with a draggable pin. User can adjust pin location.
  - **Address text field** below map: Auto-filled based on pin location, editable. Placeholder: "Enter your address or landmark".
  - **Saved addresses** (if returning user): Quick-select chips for previously used addresses (e.g., "🏠 Home", "🏢 Office").
  - **"Use Current Location"** button with GPS icon.
- **Contact phone**: Pre-filled from registration, editable. "We'll share this with the professional for coordination."
- **Additional instructions** (optional): Text field for access notes. Placeholder: "Any special instructions? (e.g., 'Ring the gate bell twice', 'Third floor, no elevator')".
- **"Next"** button.

### Step 4: Review & Confirm
- **Header**: "Review Your Booking" / "ቦታ ማስያዣዎን ይመልከቱ"
- A **summary card** showing all booking details:
  - **Professional**: Photo, name, rating (mini-card).
  - **Service**: Selected service name and description.
  - **Date & Time**: Formatted nicely (e.g., "Monday, May 12, 2026 at 10:00 AM").
  - **Location**: Address with a small static map preview.
  - **Photos attached**: Thumbnail row (if any were added).
  - Each section has an **"Edit"** text link to jump back to that step.

- **Price Breakdown**:
  - Service fee: 450 ETB
  - Urgent surcharge (if applicable): 68 ETB
  - Platform fee: 25 ETB
  - **Total: 543 ETB** (bold, large, teal)
  - Note (12sp, grey): "This is an estimate. The professional may adjust the final price based on the actual work required."

- **Payment method selector**:
  - Radio buttons: "💳 Telebirr", "🏦 CBE Birr", "💵 Cash on Completion".
  - Default: Cash on Completion (most common in Ethiopian market).
  - Each option shows a small logo/icon.

- **Terms checkbox**: "I agree to FixMate's Terms of Service and Cancellation Policy" (with links).

- **"Confirm Booking"** button (full-width, amber, large, with a lock icon indicating secure transaction). Disabled until terms are accepted.

### Confirmation Animation
- On successful booking, show a **full-screen success animation**:
  - A green checkmark animation (Lottie-style) expanding from center.
  - "Booking Confirmed!" (bold, 24sp).
  - "Your professional will confirm within 30 minutes." (14sp, grey).
  - Booking reference number: "#FX-2026-05847" (monospace, copyable).
  - Two buttons: "View Booking Details" (primary) and "Back to Home" (secondary).

### Design Specifications
- **Screen size**: 360×800px per step.
- **Step transitions**: Smooth slide-left animation between steps. Slide-right for "Back".
- **Back button**: Always available (top-left arrow and "Back" text button at bottom-left).
- **Progress persistence**: If the user leaves mid-flow and returns, restore their progress.
- **Error handling**: If a time slot becomes unavailable while the user is in the flow, show an inline alert and ask them to pick a new slot.
- **Keyboard handling**: Inputs should scroll into view when keyboard appears.

### Deliverables
- Step 1: Service selection (1 frame + with photos attached variant)
- Step 2: Date & time picker (1 frame + time slots expanded variant)
- Step 3: Location input (1 frame + map pin adjusted variant)
- Step 4: Review & confirm (1 frame)
- Confirmation success screen (1 frame)
- Error state: slot unavailable (1 frame)
