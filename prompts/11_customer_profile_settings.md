# Page 11 — Customer Profile / Settings

**Portal**: Customer App  
**Assigned To**: Nahom Sisay  
**Priority**: Medium

---

## Prompt for UI/UX Designer AI

Design the **customer profile and settings page** for FixMate. This page is accessible from the bottom navigation's "Profile" tab. It serves as the user's personal hub for managing their account, preferences, and app configuration.

### Top Section — Profile Header
- **Profile photo** (centered, 80px, circular) with an **edit icon overlay** (small camera icon at bottom-right).
- **Name** (bold, 20sp): e.g., "Chera Mihiretu".
- **Phone number** (14sp, grey): "+251 9XX XXX XXXX" (partially masked for privacy display).
- **Member since** (12sp, grey): "Member since January 2026".
- **"Edit Profile"** text button (teal, below the phone number).

### Menu Sections (Grouped List)

#### Account Section
- **Personal Information** — Name, phone, email (if added). Right arrow indicator (>).
- **Saved Addresses** — Manage home, office, and other saved locations. Shows count (e.g., "2 addresses"). Right arrow.
- **Payment Methods** — Manage Telebirr, CBE Birr, or other payment integrations. Right arrow.
- **Language / ቋንቋ** — Toggle between Amharic and English. Show current selection as a subtitle (e.g., "English").

#### Activity Section
- **Booking History** — Full history of all past bookings. Right arrow.
- **Saved Professionals** — List of favorited/saved workers. Shows count (e.g., "5 saved"). Right arrow.
- **My Reviews** — Reviews the customer has written. Right arrow.

#### Preferences Section
- **Notifications** — Manage push notification preferences. Toggle switch preview (on/off). Right arrow for detailed settings.
- **Dark Mode** — Toggle switch (on/off) right-aligned. Apply immediately on toggle.
- **Data Usage** — Option to reduce data usage (compress images, disable auto-play). Right arrow.

#### Support Section
- **Help & Support** — FAQ, contact support, report an issue. Right arrow.
- **About FixMate** — App version, terms of service, privacy policy, licenses. Right arrow.
- **Share FixMate** — Share the app with friends (opens native share sheet). Share icon.

#### Danger Zone
- **Log Out** — Red text, log out icon. Tapping shows a confirmation dialog: "Are you sure you want to log out?"
- **Delete Account** — Red text, trash icon. Tapping shows a multi-step confirmation: "This will permanently delete your account and all associated data. This action cannot be undone." with a text input requiring the user to type "DELETE" to confirm.

### Menu Item Design
- Each menu item is a row (56px height):
  - Left: Icon (24px, teal or grey depending on section) + Label (16sp).
  - Right: Subtitle/value (14sp, grey) + Chevron arrow (>) or Toggle switch.
  - Separator: 1px line (#F0F0F0) between items, with section headers as grey labels (12sp, uppercase).
- Tappable area: Full row width, with ripple effect on tap.

### Design Specifications
- **Screen size**: 360×800px, vertically scrollable.
- **Section spacing**: 24px between section groups, with section header labels (e.g., "ACCOUNT", "ACTIVITY", "PREFERENCES") above each group.
- **Profile header height**: ~200px (including photo, name, and edit button).
- **Scrollable**: Profile header should scroll with content (not sticky).
- **App version**: Show at the very bottom of the scroll content: "FixMate v1.0.0" (12sp, grey, centered).

### Deliverables
- Profile/settings main page (1 frame)
- Edit profile sub-page (1 frame)
- Language selection state (1 frame)
- Logout confirmation dialog (1 frame)
- Delete account confirmation dialog (1 frame)
