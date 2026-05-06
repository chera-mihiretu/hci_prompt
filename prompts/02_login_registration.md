# Page 02 — Login / Registration (Phone + OTP)

**Portal**: Customer App  
**Assigned To**: Eliyas Siyum  
**Priority**: High (gate to entire platform)

---

## Prompt for UI/UX Designer AI

Design a **login and registration flow** for FixMate, optimized for the Ethiopian mobile market. The primary authentication method is **phone number + OTP (One-Time Password)** via SMS, reflecting the dominance of phone-based identity in Ethiopia (most users don't have email).

### Screen 1: Welcome / Entry Point
- FixMate logo at the top (smaller than splash, ~80px height).
- Welcoming headline: "Welcome to FixMate" / "ወደ FixMate እንኳን ደህና መጡ" (bilingual).
- Two prominent buttons stacked vertically:
  - **"Sign In"** — filled button, deep teal (#0D7377), white text.
  - **"Create Account"** — outlined button, teal border, teal text.
- A divider with "or" in the center.
- **"Continue as Guest"** text link — allows browsing without an account (limited functionality).
- Social login options (optional): Google sign-in button styled per Google's brand guidelines.
- At the very bottom: "By continuing, you agree to our Terms of Service and Privacy Policy" with tappable links.

### Screen 2: Phone Number Input
- Header: "Enter your phone number" with a back arrow (top-left).
- **Ethiopian flag icon** (+251) as the country code prefix, pre-selected and non-editable (or tappable to change for edge cases).
- Large phone number input field with numeric keyboard auto-triggered.
  - Placeholder: "9XX XXX XXXX"
  - Auto-format as user types: group digits for readability (9XX XXX XXXX).
  - Validation: Must start with 9, exactly 9 digits after country code.
- **"Continue"** button (full-width, amber #F5A623, disabled/grey until valid number entered).
- Below the button: "We'll send you a verification code via SMS."

### Screen 3: OTP Verification
- Header: "Verify your number" with a back arrow.
- Subtext: "Enter the 6-digit code sent to +251 9XX XXX XX XX" (show the number they entered, partially masked).
- **6 individual square input boxes** (one per digit), auto-advancing focus as each digit is entered.
  - Active box: teal border (#0D7377), slight shadow.
  - Filled box: light teal background with the digit centered.
  - Error state: red border, shake animation, "Incorrect code. Please try again." message below.
- Auto-submit when all 6 digits are entered (no manual submit button needed).
- **"Resend Code"** text link below the boxes, disabled for 30 seconds with a visible countdown timer ("Resend in 0:28").
- **"Didn't receive it? Try a voice call"** secondary option after 60 seconds.

### Screen 4: Profile Setup (New Users Only)
- Header: "Set up your profile" with a progress indicator (step 2 of 2).
- **Profile photo upload**: Circular avatar placeholder with a camera icon overlay. Tap to open camera or gallery picker.
- **Full Name** input field (required) — single field, not split into first/last (Ethiopian naming convention).
- **City** dropdown — pre-selected to "Adama" with options for nearby cities.
- **Preferred Language** toggle: Amharic / English (affects app UI language going forward).
- **"Complete Registration"** button (full-width, amber, disabled until required fields filled).

### Design Specifications
- **Screen size**: 360×800px mobile baseline.
- **Keyboard handling**: Screen content should scroll up when keyboard appears; input fields should never be hidden behind the keyboard.
- **Error states**: Red (#E53935) for errors, with specific error messages (not generic). Examples: "This number is already registered. Try signing in instead." / "Invalid phone number format."
- **Loading states**: Show a spinner overlay on the "Continue" button while sending OTP. Disable button to prevent double-tap.
- **Security note**: No passwords — the entire auth is OTP-based for simplicity and security in the Ethiopian market.
- **Accessibility**: All input fields must have visible labels (not just placeholders). Error messages must be announced to screen readers.

### Deliverables
- Welcome/entry screen (1 frame)
- Phone number input screen (1 frame + error state variant)
- OTP verification screen (1 frame + error state + resend state variants)
- Profile setup screen (1 frame)
- Interaction flow diagram connecting all screens
