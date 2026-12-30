<div align="center">

<!-- Banner Image -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FCE7F3,50:FBCFE8,100:F9A8D4&height=180&section=header&text=Bloomy%20Spring&fontSize=42&fontColor=6B2D46&animation=fadeIn&fontAlignY=38&desc=Grow%20gently%2C%20bloom%20at%20your%20own%20pace&descAlignY=62&descSize=16&descColor=8C4360" alt="Bloomy Spring Banner" width="100%"/>

<!-- Badges -->
<p align="center">
  <img src="https://img.shields.io/badge/Bloomy--Spring-v1.0.0-F9A8D4?style=for-the-badge&logoColor=6B2D46" alt="Version"/>
  <img src="https://img.shields.io/badge/React-18-FBCFE8?style=for-the-badge&logo=react&logoColor=6B2D46" alt="React 18"/>
  <img src="https://img.shields.io/badge/Tailwind--CSS-3-F472B6?style=for-the-badge&logo=tailwindcss&logoColor=FFFFFF" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Vite-Fast-FCE7F3?style=for-the-badge&logo=vite&logoColor=6B2D46" alt="Vite"/>
  <img src="https://img.shields.io/badge/Internationalized-EN%20%7C%20ID-F9A8D4?style=for-the-badge&logoColor=6B2D46" alt="i18n"/>
</p>

<p align="center">
  <em>🌸 "Grow gently, bloom at your own pace." A cozy mental wellness, self-care, and eco-habits companion app with interactive breathing guides, therapist bookings, mood tracking, petal confetti, and family support! 🍓</em>
</p>

</div>

---

## 🌸 Welcome to Bloomy Spring!

**Bloomy Spring** is an emotional wellness companion designed to make mental healthcare feel warm, approachable, and playful. Meet **Bloomy**, your tiny flower sprout mascot, who accompanies you through mood journaling, daily quests, calming breathing exercises, weekly reports, and therapist connections!

### ✨ Key Features at a Glance
- **🌿 Meet Bloomy:** Animated mascot with custom mood states and interactive reactions (`BloomyMascot.jsx`).
- **📖 Petal Journal & Mood Tracker:** Log your feelings with expressive face badges, notes, and celebratory **Petal Confetti** showers!
- **🌬️ Breathing & Mindful Oasis:** Guided breathing exercise timer with swelling expansion circles and grounding sound cues.
- **🌱 Eco Habits & Quests:** Gamified daily quests that connect mental wellbeing with caring for nature and your living space.
- **💬 Direct Care & SOS:** Confidential crisis support, instant helpline access, and therapist live chat options.
- **📅 Therapist Booking:** Browse registered therapists, book counseling slots, and enter comfortable waiting rooms.
- **👨‍👩‍👧 Family Circle:** Shared progress, joint check-ins, and mutual encouragement milestones.
- **🌏 Bilingual:** Full English & Indonesian translation system (`i18n/translations.js`).

---

## 🎀 The Color Palette & Aesthetic

Inspired by soft, blooming spring mornings and sweet strawberry pastries:

| Role | Hex Code | Purpose | Preview |
| :--- | :--- | :--- | :--- |
| **Blossom Cream** | `#FFF5F7` | Warm, calming background | ![#FFF5F7](https://via.placeholder.com/15/FFF5F7/000000?text=+) |
| **Petal Pink** | `#FBCFE8` | Card containers, navigation pills | ![#FBCFE8](https://via.placeholder.com/15/FBCFE8/000000?text=+) |
| **Strawberry Rose** | `#F9A8D4` | Primary buttons, active state indicators | ![#F9A8D4](https://via.placeholder.com/15/F9A8D4/000000?text=+) |
| **Sweet Berry** | `#EC4899` | Highlights, heart icons, badges | ![#EC4899](https://via.placeholder.com/15/EC4899/000000?text=+) |
| **Deep Plum** | `#6B2D46` | High-contrast typography, headings, borders | ![#6B2D46](https://via.placeholder.com/15/6B2D46/000000?text=+) |

---

## 🗂️ Inside the Greenhouse (Architecture)

```text
Bloomy-Spring/
├── public/                      # Static assets
├── src/
│   ├── components/
│   │   ├── feedback/
│   │   │   ├── BloomSwitch.jsx       # Cute blossom toggle switch
│   │   │   ├── ModalSheet.jsx        # Soft bottom drawer sheets
│   │   │   ├── PetalConfetti.jsx     # Celebratory falling cherry blossom petals
│   │   │   ├── Toast.jsx             # Pastel toast notifications
│   │   │   └── UsageProgress.jsx     # Flower growth & quest bar
│   │   ├── icons/
│   │   │   ├── BloomyMascot.jsx      # Animated SVG flower mascot
│   │   │   ├── MoodFace.jsx          # Expressive hand-drawn emotions
│   │   │   ├── PottedPlant.jsx       # Sprouting plant icons
│   │   │   └── TherapistAvatar.jsx   # Friendly healthcare provider badges
│   │   ├── layout/
│   │   │   ├── BottomNav.jsx         # Mobile bottom bar navigation
│   │   │   ├── DesktopHeader.jsx     # Responsive desktop top bar
│   │   │   ├── LanguageSwitcher.jsx  # EN ⇆ ID translation selector
│   │   │   └── StatusBar.jsx         # Cute health & quest status indicators
│   │   └── modals/
│   │       ├── AddQuestModal.jsx     # Add custom daily self-care goals
│   │       ├── BreathingModal.jsx    # Guided deep breathing timer
│   │       ├── CurriculumModuleModal.# Curated mental health learning modules
│   │       ├── EcoHabitsModal.jsx    # Eco-conscious grounding habits
│   │       ├── LiveChatModal.jsx     # Real-time message window with counselors
│   │       ├── ProfileModal.jsx      # Mascot pet & user profile
│   │       ├── SosModal.jsx          # Quick-access crisis support & hotlines
│   │       ├── TherapistDetailModal. # Counselor bios, credentials & reviews
│   │       ├── TicketConfirmedModal. # Appointment ticket receipts
│   │       ├── WaitingRoomModal.     # Calming waiting room before sessions
│   │       └── WeeklyReportPreview.  # Illustrated weekly wellness summary
│   ├── screens/
│   │   ├── OnboardingScreen.jsx      # Meet Bloomy & pick your goals
│   │   ├── HomeScreen.jsx            # Daily hub, quests, and mascot interactions
│   │   ├── JournalScreen.jsx         # Mood logging and thought journaling
│   │   ├── TherapistsScreen.jsx      # Catalog of mental health professionals
│   │   ├── BookingScreen.jsx         # Booking calendar and scheduler
│   │   └── FamilyScreen.jsx          # Shared family wellness circle
│   ├── data/
│   │   └── bloomyData.js             # Static curriculum, therapists & quotes
│   ├── i18n/
│   │   ├── contentData.js            # Bilingual articles & resource content
│   │   └── translations.js           # Localization dictionary (EN & ID)
│   ├── utils/
│   │   ├── audio.js                  # Grounding chime sounds
│   │   ├── storage.js                # LocalStorage state persistence
│   │   └── ime.js                    # Input helper utilities
│   ├── App.jsx                       # Main navigation router & screen manager
│   ├── index.css                     # Tailwind directives and custom animations
│   └── main.jsx                      # App entry
├── tailwind.config.js                # Custom pastel color extended config
├── vite.config.js                    # Fast bundler setup
└── package.json                      # Project dependencies
