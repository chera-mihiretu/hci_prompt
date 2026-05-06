# Page 19 — Active Job View (In-Progress)

**Portal**: Service Professional App  
**Assigned To**: Biruh Alemayehu  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **active job view** for the FixMate professional app. This page is shown when a professional has arrived at the job location and the service is in progress. It provides job management tools: timer, progress updates, photo documentation, and completion flow.

### Top Bar
- **Back arrow** (top-left).
- **Page title**: "Active Job" / "ንቁ ሥራ".
- **Emergency/SOS button** (top-right, red): For safety emergencies.

### Job Timer (Prominent)
- Large, centered **live timer** showing elapsed work time:
  - "01:23:45" (hours:minutes:seconds, 36sp, monospace, teal).
  - Below: "Started at 10:00 AM" (12sp, grey).
- Timer controls:
  - **"Pause"** button (if break is needed — shows a break timer).
  - **"Resume"** button (after break).
  - Timer is for reference only — not directly tied to billing.

### Customer & Job Info (Compact)
- Compact card showing:
  - Customer name: "Chera Mihiretu" (full name visible since job is accepted).
  - Service: "Electrical Wiring".
  - Location: Full address shown.
  - **"Call"** and **"Message"** icon buttons (inline).

### Status Update Section
- **"Update Status"** buttons (3 large, tappable status cards):
  1. **"Arrived"** — Tap when you arrive at the location. Notifies the customer.
  2. **"Work in Progress"** — Tap when you start working.
  3. **"Completed"** — Tap when the job is done. Triggers the completion flow.
- Each status: Shows a timestamp when tapped, and greys out (completed).
- Arranged as a vertical timeline with connecting lines.

### Work Documentation Section
- **"Document Your Work"** section:
  - **"Add Photos"** button: Take before/during/after photos of the work.
  - Photo categories (tappable labels): "Before", "During", "After".
  - Uploaded photos appear as a grid of thumbnails.
  - "Documenting your work helps in case of disputes and improves your profile."

### Price Adjustment Section
- **"Adjust Final Price"** card:
  - Shows the original estimate: "Original: 450 ETB".
  - Editable field: "Final Price" — allows the professional to adjust based on actual work.
  - **"Add Notes"** text area: Explain any price changes (e.g., "Required additional wiring material").
  - Price increase limit: Flag increases >30% with a warning: "Large adjustments may require customer approval."

### Completion Flow (Triggered by "Completed" Status)
- When "Completed" is tapped, show a **completion bottom sheet**:
  1. **Final price confirmation**: Show adjusted price (or original if unchanged).
  2. **Work summary**: Brief text input — "Describe what was done" (required, 200 char max).
  3. **After photos**: Prompt to upload at least 1 "after" photo (recommended but not required).
  4. **"Submit & Complete"** button (green, full-width).
- On submission:
  - Success animation (green checkmark).
  - "Job completed! The customer will be asked to rate your service."
  - "View Earnings" button.

### Design Specifications
- **Screen size**: 360×800px.
- **Timer prominence**: The timer should be the most visually dominant element.
- **Keep-alive**: This screen should prevent the phone from sleeping (note in annotations).
- **Status updates**: Each status change triggers a push notification to the customer.
- **Offline handling**: If internet drops during an active job, cache all data locally and sync when reconnected. Show offline indicator.

### Deliverables
- Active job — arrived, work not started (1 frame)
- Active job — work in progress with timer running (1 frame)
- Active job — with documentation photos (1 frame)
- Completion bottom sheet (1 frame)
- Job completed success screen (1 frame)
