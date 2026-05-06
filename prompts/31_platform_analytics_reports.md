# Page 31 — Platform Analytics & Reports

**Portal**: Admin Dashboard (Web)  
**Assigned To**: Chera Mihiretu  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **platform analytics and reports page** for the FixMate admin dashboard. This is the deep-dive analytics page where admins can generate custom reports, analyze platform trends, and export data for stakeholders.

### Page Header
- **Title**: "Analytics & Reports" (24sp, bold).
- **Date range selector** (prominent, right-aligned): Custom date range picker with presets.
- **"Export Report"** button (top-right): Exports current view as PDF or CSV.

### Overview Metrics Row
- 6 metric cards (compact, horizontal row):
  1. **Total Revenue**: "892,500 ETB" (trend: +18% ↑)
  2. **Total Bookings**: "2,847" (trend: +12% ↑)
  3. **Active Users**: "1,234" (trend: +5% ↑)
  4. **New Registrations**: "156" (this month)
  5. **Average Rating**: "4.6★"
  6. **Dispute Rate**: "1.2%" (trend: -0.3% ↓ — good)

### Charts Section (Full-Width Charts)

#### Revenue Analytics
- **Revenue chart** (line/area chart, full-width):
  - Total revenue over time (daily/weekly/monthly granularity toggle).
  - Breakdown toggles: "Platform Fees", "Transaction Volume", "Professional Payouts".
  - Comparison overlay: "Compare with previous period" checkbox — shows a second, fainter line.

#### Booking Analytics
- **Booking volume chart** (bar chart):
  - Daily booking count, colored by status (completed: green, cancelled: red, disputed: orange).
  - **Booking completion rate** overlay line (percentage, right Y-axis).
- **Booking by category** (horizontal bar chart):
  - Each service category ranked by booking count.
  - Example: Electrical (412), Plumbing (298), Painting (187), etc.

#### User Analytics
- **User growth chart** (stacked area chart):
  - Customer registrations vs Professional registrations over time.
  - **Retention rate** line overlay.
- **User demographics** (pie charts row):
  - By city, by user type, by age range (if collected).

#### Service Quality Analytics
- **Average rating over time** (line chart): Monthly average platform rating trend.
- **Rating distribution** (bar chart): Count of 1-star through 5-star reviews.
- **Top-rated professionals** (table): Top 10 by rating, with job count.
- **Most reported issues** (horizontal bar chart): Common dispute/complaint categories.

### Report Builder Section
- A **"Custom Report"** section at the bottom:
  - **Report type dropdown**: "Booking Report", "Financial Report", "User Report", "Performance Report".
  - **Metrics selection** (multi-select checkboxes): Choose which metrics to include.
  - **Grouping**: "Group by" dropdown: "Day", "Week", "Month", "Category", "City".
  - **Filters**: Apply any combination of filters (date range, category, city, user type).
  - **"Generate Report"** button (teal).
  - **"Schedule Report"** option: Auto-send weekly/monthly reports via email.

### Design Specifications
- **Screen size**: 1440×900px (desktop), scrollable.
- **Chart interactivity**: All charts should be interactive — hover for tooltips, click to drill down, zoom on time range.
- **Print-friendly**: The page should have a print-friendly stylesheet for generating reports.
- **Data loading**: Show loading spinners for each chart independently (they may load at different speeds).
- **Responsive tables**: Tables should be horizontally scrollable on smaller screens.

### Deliverables
- Analytics page — full view with all chart sections (1 wide frame or scrollable mockup)
- Revenue chart with comparison overlay (1 frame)
- Custom report builder (1 frame)
- Exported PDF report preview (1 frame)
