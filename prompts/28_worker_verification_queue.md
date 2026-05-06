# Page 28 — Worker Verification Queue

**Portal**: Admin Dashboard (Web)  
**Assigned To**: Eliyas Siyum  
**Priority**: High (core admin function)

---

## Prompt for UI/UX Designer AI

Design the **worker verification queue page** for the FixMate admin dashboard. This is one of the most important admin pages — it's where admins review and approve or reject professional registrations. This directly impacts FixMate's core value proposition of "verified professionals."

### Page Header
- **Title**: "Verification Queue" (24sp, bold).
- **Subtitle**: "Review and verify professional applications" (14sp, grey).
- **Stats bar** (right-aligned): "5 pending · 12 approved today · 2 rejected today".

### Filter & Sort Bar
- **Filter tabs**: "All Pending (5)", "Under Review (2)", "Needs Info (1)", "Approved", "Rejected".
- **Sort dropdown**: "Oldest First" (default — FIFO), "Newest First", "Priority".
- **Search**: Search by applicant name, phone, or application ID.

### Application Cards List
- Vertical list of professional application cards.
- Each card (full-width, ~200px height):

  **Left Column (25%)**:
  - Applicant's uploaded profile photo (80px, rounded).
  - If no photo: Grey placeholder silhouette.
  - **Application date**: "Applied: May 3, 2026" (12sp, grey).
  - **Days pending**: "3 days ago" (amber if >2 days, red if >5 days).

  **Center Column (50%)**:
  - **Name** (bold, 18sp): "Abebe Kebede".
  - **Phone**: "+251 9XX XXX XXXX".
  - **City**: "Adama".
  - **Primary Skill**: "Electrician" (pill badge, teal).
  - **Experience**: "5 years".
  - **Document status** (icon checklist):
    - ✅ Government ID uploaded
    - ✅ Selfie uploaded
    - ⚠️ Trade license: Not provided
    - ✅ Work photos: 4 uploaded

  **Right Column (25%)**:
  - **"Review"** button (primary, teal, medium size).
  - **Quick actions** dropdown (three dots): "Approve", "Reject", "Request More Info", "Flag".
  - **Priority tag** (if auto-flagged): "High Priority" (red) for re-submissions or escalated cases.

### Review Detail Modal/Page
- When "Review" is clicked, open a **full-width detail panel** (or modal, or side panel):

  **Document Verification Section**:
  - **Government ID**: Front and back images, side by side, zoomable.
    - Below each image: "Approve" (green checkmark button) / "Reject" (red X button) / "Unclear — Request Resubmission" (amber button).
  - **Selfie Comparison**: Selfie photo next to the ID photo, side by side.
    - "Does the selfie match the ID?" — "Yes" / "No" / "Unclear" buttons.
  - **Trade License** (if uploaded): Document image viewer.

  **Applicant Information Summary**:
  - Full name, date of birth, city, kebele.
  - Skills selected, years of experience.
  - Bio text they wrote.
  - Languages spoken.

  **Work Portfolio**:
  - Grid of uploaded work photos (clickable for full-size).

  **Admin Notes Section**:
  - Text area for admin to leave internal notes (only visible to other admins).
  - Example: "ID appears valid. Selfie match confirmed. No trade license — acceptable for general maintenance category."

  **Decision Section**:
  - Three large action buttons:
    - ✅ **"Approve"** (green, filled): Approves the professional. Triggers a notification to them.
    - ❌ **"Reject"** (red, filled): Rejects with a reason (dropdown: "ID not readable", "Selfie doesn't match", "Suspected fraud", "Under 18", "Other" + text input).
    - ⚠️ **"Request More Info"** (amber, outlined): Sends a message to the applicant asking for additional documents or clarification.
  - **Confirmation dialog** for each action: "Are you sure you want to approve Abebe Kebede as a verified electrician? This will make their profile visible to customers."

### Batch Actions
- Checkbox on each card for multi-select.
- Batch action bar (appears when items selected): "Approve Selected (3)", "Reject Selected", "Assign to Me".

### Design Specifications
- **Screen size**: 1440×900px (desktop).
- **Layout**: Uses the admin sidebar (same as Page 27). Main content area for the queue.
- **Review panel**: Can be a right-side sliding panel (60% width), a modal, or a separate page — choose the pattern that best supports comparing documents.
- **Image viewer**: Must support zoom, rotate, and pan for document verification.
- **Audit trail**: Below each application, show a history log: "May 3 — Application submitted", "May 4 — Assigned to Admin Daniel", "May 5 — Approved by Admin Daniel".
- **Auto-assignment**: Note that applications can be auto-assigned to specific admins based on workload.

### Deliverables
- Verification queue list (1 frame)
- Review detail panel — with document images (1 frame)
- Document comparison view (ID vs selfie side by side) (1 frame)
- Rejection reason modal (1 frame)
- Batch selection mode (1 frame)
