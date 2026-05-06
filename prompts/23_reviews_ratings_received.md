# Page 23 — Reviews & Ratings Received

**Portal**: Service Professional App  
**Assigned To**: Siham Kasim  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **reviews and ratings received page** for the FixMate professional app. This page shows professionals all the reviews and ratings they've received from customers, with analytics to help them improve their service quality.

### Top Bar
- **Back arrow** (top-left).
- **Page title**: "My Reviews" / "ግምገማዎቼ".

### Rating Overview Card (Top)
- Full-width card with the professional's aggregate rating:
  - **Large rating number**: "4.8" (48sp, bold, teal) with a large star icon.
  - **"out of 5.0"** (14sp, grey, beside the number).
  - **Total reviews**: "Based on 47 reviews" (14sp, grey).
  - **Rating distribution** — horizontal bar chart:
    - 5 stars: ████████████ 35 (74%)
    - 4 stars: ████ 8 (17%)
    - 3 stars: █ 2 (4%)
    - 2 stars: ░ 1 (2%)
    - 1 star: ░ 1 (2%)
  - Each bar: Teal fill, proportional to count, with the count and percentage labeled.

### Category Ratings
- **3 secondary rating averages** (horizontal row, evenly spaced):
  - ⭐ **Quality**: 4.9
  - 👔 **Professionalism**: 4.7
  - ⏰ **Punctuality**: 4.6
- Each shown as a small radial chart or just a number with a mini-bar below.

### Rating Trend
- A **mini line chart** showing rating trend over time (last 6 months).
- X-axis: Months. Y-axis: Average rating (3.0–5.0 range).
- Helps the professional see if they're improving or declining.

### Filter & Sort
- Horizontally scrollable filter chips:
  - **"All"** (default)
  - **"5 Stars"**, **"4 Stars"**, **"3 Stars"**, **"1-2 Stars"**
  - **"With Photos"**
  - **"Most Recent"**, **"Highest"**, **"Lowest"**

### Individual Reviews List
- Vertical list of reviews:
  - **Customer avatar** (32px, circular) + **Customer name** (first name + last initial): "Chera M."
  - **Star rating**: ★★★★★ (inline, amber).
  - **Date**: "May 12, 2026" (12sp, grey).
  - **Service type tag**: "Electrical Wiring" (small pill, teal).
  - **Review text** (14sp): "Abebe arrived on time and did an excellent job fixing the wiring in our bedroom. Very professional and clean work. Highly recommended!"
  - **Photos** (if attached): Thumbnail row of work photos submitted by the customer.
  - **Professional's reply** (if replied): Indented, with a "You replied:" label.
    - Grey background card, the professional's response text.
    - Date of reply.
  - **"Reply"** text button (if not yet replied): Opens a text input to respond to the review.

### Reply to Review
- Tapping "Reply" expands an inline text area below the review:
  - Placeholder: "Thank the customer or address their feedback..."
  - Character limit: 300 characters.
  - **"Post Reply"** button (small, teal).
  - Note: "Your reply is public and visible to all customers viewing your profile."

### Negative Review Handling
- Reviews with 1–2 stars have a subtle **red left-border** for visibility.
- Below negative reviews, show: "Need help with this review? Contact Support" link.
- Option to **flag** a review (three-dot menu → "Report this review") if it violates platform guidelines.

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Review spacing**: 16px between reviews, with 1px dividers.
- **Photo lightbox**: Tapping a review photo opens a full-screen lightbox.
- **Encouraging empty state**: If no reviews yet (new professional), show: "Complete your first job to start receiving reviews! Positive reviews help you attract more customers."

### Deliverables
- Reviews page — with overview stats and reviews (1 frame)
- Reviews page — filtered by star rating (1 frame)
- Reply to review expanded (1 frame)
- Negative review with flag option (1 frame)
- Empty state (1 frame)
