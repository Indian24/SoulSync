# 🌟 SoulSync — Frontend (Developer Enablement / Trainee DRE Ready)

> **Purpose:** This repository is structured and documented to demonstrate **developer enablement** skills—clean onboarding, runnable sample code, reusable components, and clear documentation—aligned with a **Trainee Developer Relations Engineer (DRE)** role.

---

## TL;DR (For Recruiters)
- Clone → `npm install` → `npm run dev` (runs in minutes)
- Open `docs/SETUP.md` and `docs/ARCHITECTURE.md`
- Review reusable components in `src/components/` and integration patterns in `src/lib/`
- Clean repo hygiene (env handling, docs, linting)

---

## 🚀 Features (What this frontend demonstrates)
- Authentication UI (Login / Signup / Logout)
- User dashboard & profile pages
- Emotion tracking & journaling UI patterns
- Real-time chat frontend components (WebSocket-ready)
- Reusable UI primitives (avatar, button, input, dialog)
- Responsive & accessibility-aware layouts

---

## 🛠 Tech Stack
- **Framework:** React + Vite
- **Styling:** CSS Modules (Tailwind-ready)
- **State:** Redux Toolkit + Context API
- **Networking:** Axios + Socket patterns
- **Tooling:** ESLint, Vite
- **Deployment:** Vercel / Netlify / GitHub Pages

---

## 📂 Project Layout


/
├─ src/
│  ├─ assets/           # images, lotties
│  ├─ components/       # reusable UI & sample widgets
│  ├─ context/          # socket / auth providers
│  ├─ pages/            # route-level screens (auth, chat, profile)
│  ├─ store/            # redux slices
│  └─ lib/              # api-client, helpers, constants
├─ docs/
│  ├─ SETUP.md
│  └─ ARCHITECTURE.md
├─ .env.example
├─ package.json
└─ README.md



## ⚙️ Quickstart (Terminal-first)

git clone https://github.com/Indian24/SoulSync
cd SoulSync

npm install
npm run dev
# open the URL printed by Vite (usually http://localhost:5173)

# production build
npm run build

# preview build
npm run preview

# lint
npm run lint


## 🔐 Environment Variables

Create a `.env` file using `.env.example` as reference:


VITE_API_BASE_URL=https://api.example.com
VITE_SOCKET_URL=wss://socket.example.com


> `.env` is intentionally excluded from version control.



## 📘 Developer Documentation

* **`docs/SETUP.md`** — step-by-step onboarding
* **`docs/ARCHITECTURE.md`** — architecture decisions & extension points
* **This README** — purpose, features, and how to run



## 🔁 How this Repo Maps to a Trainee DRE Role

| Responsibility          | Evidence in Repo               |
| ----------------------- | ------------------------------ |
| Write sample apps       | Reusable UI + chat demo        |
| Help developers onboard | `docs/SETUP.md`                |
| Communicate clearly     | `docs/ARCHITECTURE.md`, README |
| Maintain libraries      | `src/components/ui/*`          |
| JS & modern tooling     | React, Vite, ESLint            |



## 🧠 Interview Talking Points (Use This)

> “SoulSync is a frontend sample app designed for developer enablement. I focused on fast onboarding, reusable components, clear documentation, and clean repo hygiene so other developers can learn and contribute quickly.”



## 🧾 Resume Bullets (Copy/Paste)

* Built and documented a frontend **sample application** focused on developer enablement and onboarding.
* Implemented reusable UI components and real-time chat patterns to demonstrate integrations.
* Ensured secure repo hygiene with environment isolation and clear documentation.



## 🛠 Adding New Samples (DRE Workflow)

1. Create `src/samples/<feature>/README.md` (purpose + usage)
2. Add a small demo component
3. Link it in `docs/SETUP.md`
4. Commit and open a PR explaining developer benefit


## 🧪 Testing & Linting (Recommended)

"scripts": {
  "dev": "vite",
  "build": "vite build",
  "preview": "vite preview",
  "lint": "eslint --ext .js,.jsx,.ts,.tsx src/",
  "test": "jest"
}


## 🚩 Troubleshooting

* **`package.json` not found:** ensure you’re in the repo root
* **PowerShell path with spaces:** wrap paths in 

cd "C:\Users\do do\Documents\vs_code\SoulSync"


* **Clean install on Windows:**


Remove-Item node_modules -Recurse -Force
Remove-Item dist -Recurse -Force



## 🤝 Contributing

1. Fork the repo
2. Create a feature branch (`feature/<name>`)
3. Add docs for any sample
4. Submit a PR with screenshots or a short demo



## 🔗 Related Repositories

* Backend (optional): [https://github.com/Indian24/SoulSync-backend](https://github.com/Indian24/SoulSync-backend)



## 📜 License

Distributed under the **MIT License**.



### ⭐ Support

If you found this helpful, please give the repo a **star** ⭐
*Built with care — because every soul deserves to be heard.*

