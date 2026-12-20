# ✨ Word Wizards ADGIPS

<div align="center">

<img src="https://res.cloudinary.com/donf76gql/image/upload/v1791469094/cropped_circle_ww_logo_bxjh0m.png" width="180" alt="Word Wizards Logo">

# Word Wizards

### Official First-Year Student Development Society of ADGIPS

🌐 **Live Website:** [https://wordwizardsadgips.in/](https://wordwizardsadgips.in/)

📂 **GitHub Repository:** [https://github.com/shauryaanchalop/word-wizards](https://github.com/shauryaanchalop/word-wizards)

---

**Empower • Create • Lead • Grow**

</div>

---

## 📖 About The Project

Word Wizards is the official First-Year Student Development Society of **Akhilesh Das Gupta Institute of Professional Studies (ADGIPS)**.

This website serves as the society's digital headquarters, featuring:

* **Audition Results & Selected Members Portal** (205 Members with Search, Department, Branch & Section Filters, and Sorting)
* **Escape Room 3.0 Showcase** (Flagship Event of UTKARSH 2k27 Coming Soon Showcase & Interactive Teaser)
* **Council Generations** (Interactive Council 3.0, Council 2.0, and Council 1.0 Portfolios)
* **Society Vision & Departments**
* **Event Archives & Multimedia Galleries**
* **Faculty Mentors & Advisory Board**

The platform is engineered with a glassmorphism design system, custom GSAP micro-animations, Lenis smooth scrolling, and device compatibility across phones, touchscreen laptops, and PCs.

---

## 🌐 Live Website

Visit the official website:

### 👉 [https://wordwizardsadgips.in/](https://wordwizardsadgips.in/)

---

## 🚀 Key Features

### 🎓 Selected Members & Audition Results Portal
* **205 Selected Members**: Complete official roster of inducted students with Branch, Section, and Department badges.
* **9 Society Departments**: Direct mappings for Technical, Anchoring, Creative, Content, Event, PR & Sponsorship, Social Media, Video Editing, and Graphics, supporting students in multiple departments.
* **Instant Smart Search**: Clean, real-time search field allowing queries by student name or department keyword.
* **Department Filter Dropdown**: Filter students specifically across any of the 9 society departments.
* **Branch Filter Dropdown**: Filter students across all engineering branches (AIDS, AIML, CS, CSE, CST, ECE, IT, ME).
* **Section Filter Dropdown**: Filter across sections (Section A through W, Section G&H).
* **Multi-Attribute Sorting**: Sort results by Branch, Section, Department (A → Z / Z → A), or Name.
* **One-Click Reset**: Instant reset button returning filters, sort, and search to default state.
* **Dynamic Count & Empty State**: Live counter badge reflecting filtered count, with contextual search assistance when no match is found.
* **Audition Results Live Popup**: Modal alert welcoming freshers and directing them directly to the results directory.

### 🎪 Event Showcases & Escape Room 3.0 (UTKARSH 2k27 Flagship - Inferno Edition)
* **Highlighted Escape Room 3.0 Banner**: Headlining showcase banner positioned prominently above the Council switcher in the Events tab, featuring an animated moving magma gradient background and blazing outer fire aura.
* **Continuous Moving Fiery Gradient Border**: Blazing liquid plasma border that cycles fiery hues (crimson, neon orange, magma gold, amber) continuously around the card perimeter using GPU-accelerated gradient mask rotation.
* **Animated Corner Fire Torches**: Multi-layered SVG roaring flames in all 4 corners with independent flame tongues (outer inferno red, mid magma orange, and inner white-hot core) dancing with organic flickering keyframes.
* **Rising Floating Fire Embers**: Staggered glowing spark particles drifting upwards from the base of the card, creating an authentic high-octane inferno atmosphere.
* **Flagship Festival Branding & Hype Badges**: Highlighted as the flagship event of UTKARSH 2k27 (Annual Technical & Cultural Fest of ADGIPS) with clean teaser badging, festival capsules, and official presents header.
* **Thermal Plasma Scanner**: Sweeping thermal laser scanner line and live teaser chips on the reference poster showcase.
* **Interactive Showcase CTA Action Buttons**: Levitating fiery CTA buttons ("Stay Updated • Follow Us" and "Past Editions") with animated shimmer, fiery flare sweeps, smooth navigation to past editions, and direct Instagram updates link.
* **Event Archives**: Phase-wise archives covering Science Project Exhibition, JAM Sessions, Inductions, and Escape Room challenges across Council 3.0, 2.0, and 1.0.

### 👥 Council Profiles & Squircle Modal
* **3D Tilt Cards**: Interactive hover cards powered by GSAP perspective transformations on desktop.
* **Scrollbar-Free Modal Card**: Card modal spreads content evenly in the available viewport without scrollbars.
* **1:1 Aspect Ratio Avatars**: Profile photos rendered in a 1:1 squircle format with ambient glow, preventing clipping or distortion.
* **Direct Social Links**: Integrated Instagram and LinkedIn icons for core leadership members.

### 📱 Universal Device & Touchscreen Compatibility
* **Dynamic Pointer Cursor**: Prevents mouse disappearance on touchscreen laptops (Surface, 2-in-1, HP/Dell touch) by dynamically enabling the GSAP glowing cursor only when active mouse/trackpad movement is detected.
* **Mobile-First Responsiveness**: Tailored layouts for small screens down to 360px and mobile landscape orientations.
* **Lenis Smooth Scroll**: GPU-accelerated smooth scrolling on desktop synced with ScrollTrigger and reveal animations.
* **Keyboard Accessibility**: Global `Escape` key listeners to dismiss modals, popups, and image lightboxes.

---

## 🏛 Departments

| Department | Focus Area |
| :--- | :--- |
| 🎤 **Anchoring** | Stage Presence, Voice Modulation & Public Speaking |
| 🎨 **Graphics** | Visual Design, Digital Branding & Typography |
| 🎬 **Video Editing** | Cinematic Reels, After Effects & Visual Storytelling |
| ✍️ **Content** | Scriptwriting, Copywriting & Communications Strategy |
| 🎪 **Event Management** | End-to-End Planning, Logistics & Stage Coordination |
| 💡 **Creative** | Campus Installations, Thematic Concepts & Decor |
| 🤝 **PR & Sponsorship** | Corporate Outreach, Networking & Sponsorships |
| 📱 **Social Media** | Digital Campaigns, Campus Trends & Engagement |
| 💻 **Technical** | Web Engineering, UI/UX Design & System Administration |

---

## 🛠 Tech Stack

* **Core**: Semantic HTML5, CSS3, Vanilla Modern JavaScript (ES6+)
* **Animation & Motion**: [GSAP](https://greensock.com/gsap/) (GreenSock Animation Platform) + [ScrollTrigger](https://greensock.com/scrolltrigger/)
* **Smooth Scrolling**: [Studio Freight Lenis](https://lenis.studiofreight.com/)
* **Typography**: Google Fonts (*Cinzel Decorative*, *Playfair Display*, *Poppins*, *Montserrat*)
* **Media Optimization**: Cloudinary CDN (responsive image & reel streaming)

---

## 📂 Project Structure

```text
word-wizards/
│
├── index.html        # Main HTML structure, sections, modals & data bindings
├── styles.css        # Responsive CSS design system, glassmorphism & media queries
├── script.js         # GSAP animations, Lenis scroll, member filtering & event logic
├── robots.txt        # Search engine crawler instructions
├── sitemap.xml       # SEO XML Sitemap
├── README.md         # Project documentation
└── assets/           # Local society branding and static assets
```

---

## ⚙️ Local Development

### 1. Clone Repository
```bash
git clone https://github.com/shauryaanchalop/word-wizards.git
```

### 2. Navigate to Project
```bash
cd word-wizards
```

### 3. Run Locally
Run using any static file server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .
```
Or open `index.html` directly in your preferred web browser.

---

## 📱 Browser Compatibility

| Browser | Compatibility |
| :--- | :--- |
| Google Chrome | ✅ Full Support |
| Microsoft Edge | ✅ Full Support |
| Mozilla Firefox | ✅ Full Support |
| Apple Safari | ✅ Full Support |
| Mobile Browsers (iOS / Android) | ✅ Full Support |

---

## 👨‍💻 Developed By

### **Shaurya Anchal**
**General Secretary, Word Wizards ADGIPS**

* **GitHub:** [@shauryaanchalop](https://github.com/shauryaanchalop)
* **Website:** [wordwizardsadgips.in](https://wordwizardsadgips.in/)

---

<div align="center">

### Word Wizards ADGIPS
**Igniting the Potential.**

🌐 [https://wordwizardsadgips.in/](https://wordwizardsadgips.in/)

</div>
