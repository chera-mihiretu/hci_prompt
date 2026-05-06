# Page 20 — Earnings & Payment History

**Portal**: Service Professional App  
**Assigned To**: Biruh Alemayehu  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **earnings and payment history page** for the FixMate professional app. This page gives professionals a comprehensive view of their income, payment status, and financial history. Accessible from the "Earnings" tab in the bottom navigation.

### Top Bar
- **Page title**: "Earnings" / "ገቢ".
- **Date range selector** (top-right): Dropdown to switch between "Today", "This Week", "This Month", "Custom Range".

### Earnings Overview Card
- Full-width card (teal gradient background, white text):
  - **Available Balance**: "3,200 ETB" (bold, 32sp) — money ready to withdraw.
  - **"Withdraw"** button (white, pill-shaped, right side of balance row).
  - Below the balance, three columns:
    - **Total Earned** (this period): "18,500 ETB"
    - **Platform Fees**: "-925 ETB"
    - **Tips Received**: "+450 ETB"

### Earnings Chart
- A **bar chart or line graph** showing daily earnings for the selected period.
- X-axis: Days (Mon–Sun or dates). Y-axis: Amount in ETB.
- Tappable bars: Tap a bar to see that day's total and job count.
- Below chart: "Average daily: 2,640 ETB" (14sp, grey).

### Payment History List
- **Section title**: "Transaction History" / "የግብይት ታሪክ".
- Vertical list of transactions, grouped by date:
  - Each transaction row (~72px height):
    - **Left icon**: Green arrow (↓) for incoming payment, red arrow (↑) for withdrawal, amber arrow for tips.
    - **Description**: "Electrical Wiring — Chera M." (14sp).
    - **Date/time**: "May 12, 10:00 AM" (12sp, grey).
    - **Amount**: "+450 ETB" (green for earnings, teal for tips, red for deductions).
    - **Status**: "Paid" (green badge), "Pending" (amber badge), "Processing" (grey badge).

### Withdrawal Section
- When "Withdraw" is tapped, show a bottom sheet:
  - **Available balance**: "3,200 ETB".
  - **Withdrawal amount** input (number field with ETB suffix, max = available balance).
  - **Quick amounts**: "1,000", "2,000", "All" (tappable chips).
  - **Withdrawal method**:
    - Telebirr (phone number pre-filled).
    - CBE Birr (account number).
    - Bank Transfer (bank name + account number).
  - **Processing time**: "Withdrawals are processed within 24 hours."
  - **"Withdraw"** button (green, full-width, disabled until valid amount and method selected).

### Earnings Breakdown (Expandable)
- Collapsible section: "Earnings Breakdown":
  - By service type: "Electrical: 12,500 ETB (67%)", "Plumbing: 4,200 ETB (23%)", etc.
  - By week: Weekly comparison mini-chart.
  - Tips: Total tips, average tip per job.

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Chart library**: Design for a smooth, animated chart (consider chart.js / recharts style).
- **Number formatting**: Use Ethiopian Birr formatting — "1,250 ETB" (comma separator).
- **Sensitive data**: Earnings are private — if screenshot is detected, optional blur overlay.

### Deliverables
- Earnings page — with chart and transactions (1 frame)
- Earnings page — different date range selected (1 frame)
- Withdrawal bottom sheet (1 frame)
- Earnings breakdown expanded (1 frame)
