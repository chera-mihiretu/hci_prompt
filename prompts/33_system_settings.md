# Page 33 — System Settings & Configuration

**Portal**: Admin Dashboard (Web)  
**Assigned To**: Chera Mihiretu  
**Priority**: Low

---

## Prompt for UI/UX Designer AI

Design the **system settings and configuration page** for the FixMate admin dashboard. This page controls platform-wide settings that affect how the entire system operates.

### Page Header
- **Title**: "System Settings" (24sp, bold).
- **Subtitle**: "Configure platform behavior and system parameters".
- **Warning banner**: "Changes to system settings affect the entire platform. Please be careful." (amber background, ⚠️ icon).

### Settings Sections (Vertical Accordion)

#### 1. Platform Settings
- **Platform Name**: "FixMate" (text input, rarely changed).
- **Support Email**: "support@fixmate.et" (text input).
- **Support Phone**: "+251 XXX XXXX" (text input).
- **Default Language**: Dropdown (Amharic / English).
- **Service Area**: Map with region boundary — cities where FixMate is currently active.
- **Maintenance Mode**: Toggle — puts the platform in maintenance mode with a custom message for users.

#### 2. Booking Settings
- **Auto-cancel time**: "If professional doesn't confirm within [30] minutes, auto-cancel the booking." (number input).
- **Cancellation policy**: "Free cancellation up to [24] hours before appointment." (number input).
- **Late cancellation fee**: "[50] ETB" (number input).
- **Maximum advance booking**: "[30] days" — how far in advance users can book.
- **Request expiry time**: "[30] minutes" — how long a professional has to accept/decline a request.

#### 3. Financial Settings
- **Platform fee percentage**: "[5]%" (number input with % suffix).
- **Minimum withdrawal amount**: "[100] ETB".
- **Withdrawal processing time**: "[24] hours".
- **Supported payment methods**: Checkboxes — ☑ Telebirr, ☑ CBE Birr, ☑ Cash on Completion, ☐ Bank Transfer.
- **Currency**: "ETB (Ethiopian Birr)" (dropdown, locked for now).

#### 4. Verification Settings
- **Required documents**: Checkboxes — ☑ Government ID, ☑ Selfie, ☐ Trade License (optional), ☐ Background Check.
- **Auto-assign applications**: Toggle — automatically assign new applications to admins in round-robin.
- **Verification SLA**: "[3] business days" — target time to complete verification.
- **Re-verification interval**: "[12] months" — require re-verification annually.

#### 5. Notification Settings
- **Customer notifications**: Toggle switches for each notification type (booking updates, promotions, reminders).
- **Professional notifications**: Toggle switches for each type (new requests, payment, reviews).
- **Admin alerts**: Configure which events trigger admin notifications (disputes, verification backlog, system errors).
- **SMS provider**: Configuration for Ethio Telecom SMS gateway (API key, sender ID).

#### 6. Security Settings
- **Session timeout**: "[30] minutes of inactivity" (number input).
- **2FA requirement**: Toggle — require 2FA for all admin accounts.
- **Password policy**: Minimum length, require special characters, etc.
- **IP whitelist**: List of allowed IP addresses for admin access (optional).
- **Rate limiting**: "Max [100] API requests per minute per user" (number input).

### Save Mechanism
- **"Save Changes"** button (fixed at bottom-right, amber, large) — only enabled when changes are detected.
- **"Discard Changes"** button (grey, outlined, next to save).
- **Change confirmation modal**: "You're about to change [N] settings. This will affect all platform users. Continue?" with a summary of changes.
- **Audit log**: All settings changes are logged: "Admin Daniel changed 'Platform fee' from 5% to 7% on May 6, 2026 at 4:00 PM."

### Design Specifications
- **Screen size**: 1440×900px (desktop).
- **Accordion sections**: Collapsible sections (expand one at a time or multiple). Show a summary of current values when collapsed.
- **Input validation**: Real-time validation with clear error messages (e.g., "Platform fee must be between 0% and 30%").
- **Dangerous settings**: Settings that can break the platform (maintenance mode, fee changes) should have red borders and additional confirmation steps.
- **Environment indicator**: Show "Production" badge (red) or "Staging" badge (amber) to prevent accidental production changes.

### Deliverables
- System settings — all sections collapsed (1 frame)
- System settings — booking settings expanded (1 frame)
- System settings — financial settings expanded (1 frame)
- Change confirmation modal (1 frame)
- Maintenance mode active state (1 frame)
