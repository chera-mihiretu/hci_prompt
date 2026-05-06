# Page 10 — Rating & Review Submission

**Portal**: Customer App  
**Assigned To**: Nahom Sisay  
**Priority**: High (core feedback loop)

---

## Prompt for UI/UX Designer AI

Design the **post-service rating and review submission page** for FixMate. This page appears after a service is marked as completed (triggered by push notification or accessible from the booking detail page). The rating system is critical to FixMate's trust ecosystem.

### Trigger & Entry
- After a service is completed, show a **push notification**: "How was your experience with Abebe? Tap to rate."
- Also accessible via: Booking detail page → "Rate & Review" button.
- Show a **gentle nudge** if the user hasn't rated within 24 hours (in-app banner on home screen).

### Page Layout

#### Top Section — Context Reminder
- **Worker mini-card**: Photo (56px, circular), name, service type, and date.
  - Example: "Abebe Kebede · Electrical Wiring · May 12, 2026"
- Brief text: "How was your experience?" / "ተሞክሮዎ እንዴት ነበር?" (18sp, bold, centered).

#### Star Rating (Primary)
- **5 large interactive stars** (each ~48px), centered horizontally.
- Default state: All grey outlines (unfilled).
- On tap: Stars fill with amber (#F5A623) from left to right, with a subtle scale animation on each star.
- Below the stars, show a **dynamic label** based on selection:
  - 1 star: "Terrible" / "አስከፊ" (red text)
  - 2 stars: "Poor" / "ደካማ" (orange text)
  - 3 stars: "Okay" / "ደህና" (amber text)
  - 4 stars: "Good" / "ጥሩ" (light green text)
  - 5 stars: "Excellent!" / "በጣም ጥሩ!" (green text)

#### Category Ratings (Secondary — Optional)
- Below the main stars, show 3 specific rating categories with smaller star rows (5 stars each, 24px):
  - **Quality of Work** / "የስራ ጥራት"
  - **Professionalism** / "ሙያዊነት"
  - **Punctuality** / "ሰዓት አክባሪነት"
- These are optional — can be skipped. Show them collapsed by default with a "Rate specific aspects" expandable section.

#### Written Review
- **Text area**: "Tell others about your experience" / "ስለ ተሞክሮዎ ለሌሎች ይንገሩ"
- Placeholder text (grey, italic): "Was the worker professional? Was the job done well? Would you recommend them?"
- Character limit: 500 characters with live counter (e.g., "123/500").
- Minimum: No minimum required (review text is optional).
- **Smart suggestions** (tappable chips above the text area for quick reviews):
  - "Very professional", "Arrived on time", "Great quality work", "Fair pricing", "Would recommend", "Needs improvement".
  - Tapping a chip appends it to the text area.

#### Photo Upload
- **"Add Photos"** button with a camera icon.
- Allows uploading 1–5 photos of the completed work.
- Show uploaded photos as thumbnails (80×80px, rounded 8px) with an × to remove.
- Encourage uploads: "Photos help other customers!" (12sp, grey).

#### Tip Section (Optional)
- **"Leave a Tip"** card (light amber background):
  - Quick-select tip amounts: "50 ETB", "100 ETB", "200 ETB", "Custom".
  - "Custom" opens a number input field.
  - "Tips are 100% paid to the professional."
  - Can be skipped — "No tip" text link.

### Submit Section
- **"Submit Review"** button (full-width, amber, large, 48px height).
- Below the button: "Your review will be public and helps other customers make decisions."
- **"Skip for Now"** text link (grey) — allows skipping without rating. Show a confirmation dialog: "Are you sure? Your feedback helps improve service quality."

### Success State
- After submission, show a **thank-you screen**:
  - Confetti animation (subtle, brief).
  - "Thank you for your review!" (22sp, bold, teal).
  - The submitted star rating displayed below.
  - "Your feedback helps FixMate build a trusted community." (14sp, grey).
  - Two buttons: "Back to Home" (primary) + "View Booking" (secondary).

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Star interaction**: Must feel satisfying — use haptic feedback indication (note in annotations), smooth fill animation, and a slight bounce on tap.
- **Accessibility**: Stars must be operable via screen reader with labels ("1 out of 5 stars", "2 out of 5 stars", etc.).
- **Offline support**: If the user is offline, queue the review and submit when connection is restored. Show: "Your review will be submitted when you're back online."
- **Anti-abuse**: Note in the design that the system only allows one review per completed booking (no duplicate submissions).

### Deliverables
- Rating & review page — default/empty state (1 frame)
- Rating & review page — with all fields filled (1 frame)
- Category ratings expanded (1 frame)
- Thank-you / success screen (1 frame)
- Skip confirmation dialog (1 frame)
