# PushtiPlate · Nutrition Intelligence

> **"See what your plate is missing before you finish eating."**

**PushtiPlate** is a lightweight, single-file web application that helps users build a day of meals from everyday Bangladeshi foods, calculate personalized daily nutrition targets, track a live nutrition score out of 100, and fix nutrient gaps with one-tap suggestions.

Built as a preliminary prototype by **Team Zero Byte** (*"Turning null into new"*) for the **International AI Builders Congress** — *Challenge: Nutrition Intelligence*.

**Live Demo:** [https://pushtiplate.netlify.app/](https://pushtiplate.netlify.app/)

<!-- Optional: Once you add a screenshot at assets/preview.png, uncomment the line below -->
<!-- ![PushtiPlate Preview](assets/preview.png) -->

---

## Key Features

- **Personalized Daily Targets**
  - Uses the **Mifflin-St Jeor** formula based on age, sex, weight, height, activity level, and goal (*Lose weight*, *Stay the same*, or *Gain weight*), with a 1,200 kcal floor.
  - Dynamically sets daily targets for Energy (kcal), Protein, Carbs, Fat, Fiber, Iron, Calcium, and Vitamin C.

- **31 Everyday Bangladeshi Foods (Bilingual Search)**
  - Preloaded with 31 common items across 4 categories: **Staples (8)**, **Protein (9)**, **Vegetables (6)**, and **Dairy & fruit (8)**.
  - Search instantly in **English or Bangla** (e.g., `dal` or `মাছ`) and filter by food group.

- **Daily Meal Builder**
  - Log meals across **Breakfast**, **Lunch**, **Snack**, and **Dinner**.
  - Adjust servings in `0.5` increments, edit quantities directly, remove items, or tap **"Try a sample day"** for an instant demo.

- **Live Nutrition Score & Visual Breakdown**
  - Animated SVG score ring (0–100) averaging 6 core nutrients: **Energy, Protein, Fiber, Iron, Calcium, and Vitamin C**.
  - Real-time macro split bar (**Protein / Carbs / Fat** calorie percentage) with smart contextual insights.
  - Individual progress bars for all 8 tracked nutrients (highlighting shortages below 70% and overages above 115%).

- **One-Tap Gap Suggestions**
  - Whenever Protein, Fiber, Iron, Calcium, or Vitamin C drops below **70%** of the daily target, PushtiPlate recommends up to 2 nutrient-dense foods (under 350 kcal) that can be added in one click.

- **Custom Ingredients**
  - Users can add their own foods and serving sizes; leaving calories blank automatically calculates energy from macros (`4×protein + 4×carbs + 9×fat`).

- **Accounts & Admin Panel (Demo Mode + Firebase Ready)**
  - Runs out of the box in **Demo Mode** using browser `localStorage` (with Web Crypto **SHA-256** password hashing).
  - Pre-wired with **Firebase v10.12.2** (Authentication & Firestore) for cloud sync and shared data when configured.
  - Built-in **Admin Panel** to toggle features, post an announcement banner, add/remove global foods, and hide/unhide built-in items.

- **Responsive & Accessible**
  - Works smoothly across desktop and mobile viewports with keyboard focus rings, ARIA labels/live regions, and `prefers-reduced-motion` support.

---

## Tech Stack

- **Frontend:** Pure HTML5, CSS3, and Vanilla JavaScript (zero build tools or bundlers)
- **Typography:** Google Fonts (`Bricolage Grotesque`, `Source Sans 3`, `Noto Sans Bengali`)
- **Backend (Optional):** Firebase v10.12.2 Compat (`firebase-app`, `firebase-auth`, `firebase-firestore`)
- **Persistence (Default):** Browser `localStorage`
- **Deployment:** Netlify

---

## How to Run Locally

Because PushtiPlate is a single-file app, no installation or package manager is required:

1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/pushtiplate.git](https://github.com/YOUR_USERNAME/pushtiplate.git)
   ```
2. Open `index.html` directly in any modern web browser (or serve it with a local server like VS Code Live Server).

---

## Optional: Enabling Firebase

By default, the app runs in **Demo Mode** (`const FB = null;`) so all accounts and logs stay inside the user's browser. To enable real cloud accounts and shared admin updates:

1. Create a Firebase project with **Email/Password Authentication** and **Cloud Firestore**.
2. Paste your config object into `index.html`:
   ```js
   const FB = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_PROJECT.firebaseapp.com",
     projectId: "YOUR_PROJECT_ID",
     appId: "YOUR_APP_ID"
   };
   ```
3. Replace `ADMINS = ["admin@demo.com"]` with your own admin email(s), remove the local demo admin password fallback, and configure Firestore Security Rules before production use.

---

## Project Structure

```text
pushtiplate/
├── index.html   # Complete app (HTML, CSS, JS, Bangladeshi food database, Firebase hooks)
├── LICENSE      # MIT License
└── README.md    # Project documentation
```

---

## Event & Team

- **Event:** International AI Builders Congress <!-- Add DIU / official event link here when available -->
- **Track / Challenge:** Nutrition Intelligence (Preliminary Prototype)
- **Team:** **Zero Byte** — *"Turning null into new"*

| Member | Team Status | Mode |
| --- | --- | --- |
| **Mushfiqur Rimel** | Leader | In-person (BD) |
| **Shahajalal Sarker Samin** | Member | In-person (BD) |
| **Arefin Abesh** | Member | In-person (BD) |
| **Kaif Ahsan** | Member | In-person (BD) |
| **Ashraf Noman** | Member | In-person (BD) |

---

## Disclaimer

Nutrient values in PushtiPlate are approximate averages for typical serving sizes. This tool is built for general educational guidance and is **not** medical or clinical nutrition advice.

---

## License

This project is licensed under the [MIT License](LICENSE).