# TumorCare — Interactive Tumor Awareness and Education Website

> **Explore. Understand. Learn.**

TumorCare is a responsive, accessible, multi-page educational website developed for the **Web Engineering Lab** at the Department of Software Engineering, Lahore Garrison University. It introduces five tumor categories (**Brain, Lung, Liver, Bone, and Kidney**) in plain language using an interactive SVG body map, a searchable and filterable tumor library, and a 10-question self-assessment quiz.

> **Medical Disclaimer:** TumorCare is an educational resource only. It does not diagnose, treat, or provide personal medical advice. All content links to authoritative sources including NCI, MedlinePlus, WHO, and SEER.

---

## Project Links

- **GitHub Repository:** `https://github.com/yashfaa010-lgtm/Tumor-care-Educatioal-website`
- **Live Deployment (Demo):** `[Insert Live Demo URL here — e.g., https://username.github.io/TumorCare/]`

---

## Team Members

| Name | Roll No | Role |
| :--- | :--- | :--- |
| **Yashfa Amjad** | Fa-24-BSSE-213 | Team Lead / Front-End Developer |
| **Seher Jawad** | Fa-24-BSSE-083 | Content, Logic & QA Developer |

**Submitted to:** Ma’am Laraib Tariq

---

## Key Features

- **Home Page (`index.html`):** Overview hero section, five tumor category cards linking directly to details, a 3-step usage guide, and a medical disclaimer.
- **Interactive Body Map (`explore.html`):** Clickable and keyboard-accessible 2D SVG body map with paired region buttons and a dynamic information panel.
- **Tumor Library (`tumors.html`):** Real-time keyword search, category filter buttons, and a Bootstrap modal displaying 8 structured accordion sections per tumor category with external source references. Supports direct deep-linking (e.g., `tumors.html?t=brain`).
- **Learning Center (`learning.html`):** 10-question interactive quiz with instant visual feedback, explanations, source links, a progress bar, and a final score screen with restart functionality.
- **About & Contact (`about.html`):** Project objectives, covered categories, medical reference cards, and a client-side validated demonstration contact form.
- **Shared UX & Accessibility:** Fixed responsive navbar, persistent Light/Dark theme toggle (`localStorage`), back-to-top button, skip-to-content link, ARIA live regions, and `prefers-reduced-motion` support.

---

## Technologies Used

- **Core:** HTML5, CSS3 (CSS Variables & Media Queries), JavaScript
- **Libraries & Frameworks (via CDN):** Bootstrap 5.3.3, Bootstrap Icons 1.11.3, jQuery 3.7.1, Google Fonts (Inter & Plus Jakarta Sans)
- **Graphics & Storage:** Inline SVG, Browser `localStorage` (theme preference only)
- **Hosting:** GitHub Pages (HTTPS enabled)

---

## Folder Structure

```text
TumorCare/
├── index.html
├── explore.html
├── tumors.html
├── learning.html
├── about.html
├── css/
│   └── style.css
├── js/
│   ├── main.js
│   ├── tumors.js
│   ├── explore.js
│   ├── quiz.js
│   └── contact.js
└── images/
    ├── body-map.svg
    ├── brain.png
    ├── lungs.png
    ├── liver.png
    ├── bones.png
    └── kidneys.png
```

---

## How to Run the Project

> **Note on `npm install` / `npm run dev`:** TumorCare is a pure static multi-page front-end website built with HTML5, CSS3, JavaScript, jQuery, and Bootstrap via CDN. It does **not** use Node.js, Vite, or React, so no build step or package installation (`npm install` / `npm run dev`) is required.

### Option 1: Run with VS Code Live Server (Recommended)

1. Clone the repository:
   ```bash
   git clone https://github.com/yashfaa010-lgtm/Tumor-care-Educatioal-website
   cd TumorCare
   ```
2. Open the `TumorCare` folder in **Visual Studio Code**.
3. Install/enable the **Live Server** extension.
4. Right-click `index.html` and select **Open with Live Server**.

### Option 2: Open Directly in a Browser

1. Download or extract the `TumorCare` project folder.
2. Double-click `index.html` to open it in Google Chrome, Microsoft Edge, or Mozilla Firefox.

*(An active internet connection is required to load Bootstrap, Bootstrap Icons, jQuery, and Google Fonts from their CDNs.)*

---

## Test Login Details

TumorCare is an open educational platform with **no user accounts, authentication system, or backend database**, so no login credentials are required to test any page.

### Dummy Inputs for Contact Form Testing (`about.html`)

To test client-side validation on the demonstration contact form, you can use the following dummy details:

| Field | Valid Dummy Input | Invalid Input (to test errors) |
| :--- | :--- | :--- |
| **Name** | `Test User` | *(leave empty or spaces only)* |
| **Email** | `testuser@example.com` | `abc@x` |
| **Subject** | `General Feedback` | *(leave empty)* |
| **Message** | `Testing client-side validation on the TumorCare form.` | `Short` *(less than 10 characters)* |

*(The form performs client-side validation only and does not transmit or store personal data.)*

---

## Quality Assurance & Lighthouse Summary

- **Functional Tests:** 20/20 test cases passed (Playwright + manual verification across Chrome, Edge, and Firefox).
- **Responsiveness:** Verified with zero horizontal overflow at `360 px` (mobile), `768 px` (tablet), and `1366 px` (desktop).
- **Chrome DevTools Lighthouse (Desktop, after fixes):**
  - **Performance:** 97
  - **Accessibility:** 98
  - **Best Practices:** 96
  - **SEO:** 100

---

## References

- [National Cancer Institute (NCI) — Cancer Types](https://www.cancer.gov/types)
- [American Cancer Society (ACS) — Cancer Types](https://www.cancer.org/cancer/types.html)
- [MedlinePlus — U.S. National Library of Medicine](https://medlineplus.gov/)
- [World Health Organization (WHO) — Cancer](https://www.who.int/health-topics/cancer)
- [NCI SEER Program](https://seer.cancer.gov/)
