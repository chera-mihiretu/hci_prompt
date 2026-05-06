# Page 26 — Admin Login

**Portal**: Admin Dashboard (Web)  
**Assigned To**: Siham Kasim  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **admin login page** for the FixMate web-based admin dashboard. This is a desktop/tablet-oriented interface for FixMate staff members who manage the platform.

### Layout
- **Centered card layout** on a full-screen background.
- **Background**: Deep teal (#0D7377) gradient (dark teal to darker teal), or a subtle geometric pattern.
- **Login card** (420px wide, centered horizontally and vertically):
  - White background, rounded corners (16px), shadow (elevation 4).
  - Padding: 40px.

### Card Contents
- **FixMate logo** (centered, 120px wide) at the top of the card.
- **"Admin Dashboard"** label below logo (14sp, grey, uppercase, letter-spaced).
- **Email input field**: Label "Email Address", placeholder "admin@fixmate.et". Full-width, 48px height, rounded 8px.
- **Password input field**: Label "Password", placeholder "••••••••". Full-width, 48px height, rounded 8px. Toggle eye icon to show/hide password.
- **"Remember me"** checkbox (left-aligned, 14sp label).
- **"Forgot Password?"** text link (right-aligned, teal, 14sp).
- **"Sign In"** button: Full-width, 48px height, amber (#F5A623), white text, bold, rounded 8px. Hover state: Slightly darker amber.
- **Error states**: Red border on input fields + error message below field. Example: "Invalid email or password. Please try again."

### Additional Security
- **Two-factor authentication (2FA)**: After email/password, show a second screen:
  - "Enter the 6-digit code from your authenticator app."
  - 6 individual input boxes (same OTP style as customer flow).
  - "Resend code" / "Use backup code" links.

### Footer
- Below the card: "© 2026 FixMate. All rights reserved." (12sp, white text on the teal background).
- "Need help? Contact IT support" link.

### Design Specifications
- **Screen size**: 1440×900px (desktop baseline), responsive down to 768px (tablet).
- **No sign-up**: Admin accounts are created internally — no "Create Account" option.
- **Branding**: Professional, minimal, secure feeling. No illustrations or playful elements.
- **Loading state**: Button shows spinner inside on click, field inputs disabled during submission.
- **Session timeout**: Note in annotations that the session should timeout after 30 minutes of inactivity with a re-login prompt.

### Deliverables
- Admin login page (1 frame)
- 2FA verification screen (1 frame)
- Error state (1 frame)
