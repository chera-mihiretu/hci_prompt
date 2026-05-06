# Page 15 — Professional Onboarding / Registration

**Portal**: Service Professional App  
**Assigned To**: Biruh Alemayehu  
**Priority**: High

---

## Prompt for UI/UX Designer AI

Design the **professional onboarding and registration flow** for FixMate. This is a multi-step registration specifically for service professionals (electricians, plumbers, painters, etc.) who want to join the platform. The process collects identity verification documents, skill information, and sets up their professional profile.

### Entry Point
- From the main login screen, a "Join as a Professional" link/button leads here.
- Or a separate "FixMate for Professionals" branded entry (could be a separate app or a role-switch within the same app).

### Step Progress Indicator
- A **5-step progress bar** at the top:
  ① Phone Verification → ② Personal Info → ③ Skills & Services → ④ ID Verification → ⑤ Profile Setup
- Same styling as customer booking flow: teal filled for completed, teal outlined for current, grey for upcoming.

### Step 1: Phone Verification
- Same as customer login flow (phone number + OTP).
- After verification, check if the number is already registered as a customer — if so, offer to "upgrade" to a professional account.

### Step 2: Personal Information
- **Full Name** (text input, required).
- **Date of Birth** (date picker, required — must be 18+).
- **Gender** (dropdown: Male, Female, Prefer not to say).
- **City** (dropdown, default "Adama").
- **Kebele/Subcity** (dropdown or text input — specific to Ethiopian administrative divisions).
- **Emergency Contact Name & Phone** (optional but recommended).
- All fields have clear labels and validation messages.

### Step 3: Skills & Services
- **Primary Service Category** (single-select dropdown): Electrical, Plumbing, Painting, Dish/Satellite, General Maintenance, Cleaning, Gardening, Security Systems, HVAC, Glass & Aluminum.
- **Specific Skills** (multi-select checkboxes based on category): e.g., for Electrical — "Wiring", "Lighting", "Circuit Breakers", "Generators", "Solar Panels".
- **Years of Experience** (number input or dropdown: "Less than 1 year", "1–3 years", "3–5 years", "5–10 years", "10+ years").
- **Certifications** (optional): Text input or photo upload for any formal certifications or training.
- **Work Samples** (optional): Upload 3–6 photos of previous work. Each photo can have a caption.
  - Thumbnail previews with × to remove and a "+" button to add more.

### Step 4: ID Verification
- **Header**: "Verify Your Identity" with a trust-building subtext: "We verify all professionals to keep customers safe. Your documents are stored securely and never shared."
- **Government-issued ID**: Upload front and back photos of a national ID card (Kebele ID) or driver's license.
  - Two photo upload boxes side by side: "Front" and "Back" with camera/gallery options.
  - Show a semi-transparent overlay example of what the ID should look like.
- **Selfie Verification**: Take a live selfie for face-matching against the ID.
  - Camera view with an oval face guide overlay.
  - "Make sure your face is clearly visible and matches your ID photo."
- **Trade License** (optional): If the professional has a formal trade license, upload it.
- **Note**: "Verification usually takes 1–3 business days. We'll notify you when approved."

### Step 5: Profile Setup
- **Profile Photo**: Upload a professional photo (circular preview, minimum 400×400px recommended).
  - Tips shown: "Use a clear, well-lit photo of your face. This builds trust with customers."
- **Bio / About Me** (text area, 300 char max): A brief professional introduction.
  - Placeholder: "Tell customers about your experience and what makes your work stand out..."
- **Hourly Rate / Base Pricing** (number input with ETB suffix): Starting rate for their primary service.
- **Availability Setup**: A weekly grid showing days of the week with toggle switches:
  - Mon ☑ | Tue ☑ | Wed ☑ | Thu ☑ | Fri ☑ | Sat ☐ | Sun ☐
  - For enabled days, set working hours (e.g., 8:00 AM – 6:00 PM) with start/end time pickers.
- **Service Area**: Map with a radius slider — "How far are you willing to travel?" (1km – 20km radius from their location).

### Completion Screen
- "Application Submitted!" (bold, 22sp, centered) with a document/checkmark illustration.
- "Your application is under review. We'll verify your documents and notify you within 1–3 business days."
- **Progress tracker** showing: ✅ Application Submitted → 🔵 Under Review → ⬜ Approved
- "In the meantime, you can complete your profile to be ready when approved."
- Buttons: "Complete Profile" (primary) + "Back to Home" (secondary).

### Design Specifications
- **Screen size**: 360×800px per step.
- **Photo uploads**: Show clear instructions and example images. Indicate file size limits (max 5MB per photo).
- **Validation**: Real-time validation on each field. Show green checkmarks for completed fields.
- **Save progress**: If the user leaves mid-flow, save their progress and resume from where they left off.
- **Tone**: Professional and encouraging. Use supportive microcopy like "You're almost there!" between steps.
- **Accessibility**: All form fields must have visible labels. Photo upload areas must have text alternatives.

### Deliverables
- Step 1: Phone verification (reuse customer design, 1 frame)
- Step 2: Personal information form (1 frame)
- Step 3: Skills & services selection (1 frame + work sample upload variant)
- Step 4: ID verification with photo uploads (1 frame + selfie camera view)
- Step 5: Profile setup (1 frame)
- Application submitted / under review screen (1 frame)
