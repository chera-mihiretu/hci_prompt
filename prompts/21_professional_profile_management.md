# Page 21 — Professional Profile Management

**Portal**: Service Professional App  
**Assigned To**: Biruh Alemayehu  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **professional profile management page** for the FixMate professional app. This is where professionals edit and manage their public-facing profile — the same profile that customers see. Accessible from the "Profile" tab in the bottom navigation.

### Profile Preview Card (Top)
- A mini-preview of how the profile looks to customers:
  - Profile photo (80px, circular, with verification badge).
  - Name, title, rating, job count.
  - **"View as Customer"** text button (teal) — opens a read-only preview of the customer-facing profile page.

### Editable Sections (List)
Each section is a tappable row that navigates to an edit sub-page:

1. **Profile Photo** — Change or update photo. Shows current photo thumbnail.
2. **Bio / About Me** — Edit the professional introduction (300 char max). Shows first line preview.
3. **Skills & Services** — Add/remove skills and offered services. Shows chip tags preview.
4. **Pricing** — Update base rates for each service. Shows current primary rate.
5. **Portfolio / Work Photos** — Manage work sample gallery. Shows count (e.g., "8 photos").
6. **Availability** — Manage weekly schedule. Shows today's hours.
7. **Service Area** — Adjust travel radius on map. Shows current radius.
8. **Languages** — Select spoken languages. Shows current selections.
9. **Certifications** — Upload or manage certifications. Shows count.

### Profile Completeness Indicator
- A **progress ring** (circular, 80px) at the top of the edit section:
  - "Profile 85% complete" (number in center of ring).
  - Teal fill for completed percentage, grey for remaining.
  - Below: "Complete your profile to get more bookings!" with a list of missing items (e.g., "Add portfolio photos", "Add certifications").

### Verification Status Section
- A card showing current verification status:
  - ✅ **ID Verified** (green text, date verified).
  - ✅ **Skills Assessed** (green text).
  - ⏳ **Background Check** — "In progress" (amber text) or ✅ "Completed" (green).
  - "Need to update your documents?" text link → support.

### Account Statistics (Non-Editable)
- **Total Jobs**: 152
- **Average Rating**: 4.8★
- **Response Rate**: 95%
- **Repeat Customers**: 23%
- Displayed as a compact 2×2 grid, read-only.

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Edit pattern**: Tapping a section opens a focused edit sub-page with a "Save" button. Changes are saved per-section (not a single "save all" at the bottom).
- **Profile photo edit**: Show camera icon overlay on the current photo. Offer camera, gallery, and "remove photo" options.
- **Real-time preview**: Changes to the profile should reflect in the "View as Customer" preview immediately.

### Deliverables
- Profile management main page (1 frame)
- Profile photo edit sub-page (1 frame)
- Bio edit sub-page (1 frame)
- Profile completeness indicator highlighted (1 frame)
