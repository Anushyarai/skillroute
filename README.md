# 🇮🇳 SkillRoute AI

### India's Self-Employment Decision Engine

> **"Google Maps helps you find places. SkillRoute helps you find your fastest path to income."**

SkillRoute AI is an AI-powered platform that helps people discover the most suitable self-employment opportunities based on their **skills, assets, location, and available time**.

Unlike traditional career platforms that focus on finding jobs, SkillRoute empowers users to create sustainable income by recommending practical entrepreneurial paths tailored to their circumstances.

---

## ✨ Features

* 🎯 Personalized self-employment recommendations
* 📊 Explainable **Opportunity Score™** ranking system
* 🗺️ Northeast India focused opportunity database
* 💰 Estimated startup cost and income projections
* 📅 AI-generated 30-day action roadmap
* 💯 **First ₹100 Challenge** to help users earn their first income quickly
* 🤖 AI-powered recommendations using Claude Sonnet

---

## 🚀 How It Works

### 1️⃣ User Profile

The user provides:

* Skills
* Assets
* Location
* Available Time

---

### 2️⃣ Opportunity Score™

Each opportunity is evaluated using an explainable scoring model:

```text
Opportunity Score =
30% Skill Match
+ 25% Asset Match
+ 20% Local Demand
+ 10% Time Fit
+ 10% Startup Cost
+ 5% Risk Level
```

The platform ranks multiple self-employment options and recommends the best fit.

---

### 3️⃣ Personalized Roadmap

SkillRoute generates:

* ✅ Best opportunity
* 📊 Opportunity Score
* 💸 Estimated startup cost
* 📈 Estimated income timeline
* 💯 First ₹100 Challenge
* 🗓️ 30-Day Action Plan

---

## 🏗️ Tech Stack

* **Frontend:** React + Vite
* **Styling:** Tailwind CSS
* **AI:** Claude Sonnet (Anthropic API)

---

## 📂 Project Structure

```text
skillroute/
│
├── src/
│   ├── data/
│   │   └── opportunities.js
│   │
│   ├── components/
│   │   ├── Screen1_Onboarding.jsx
│   │   ├── Screen2_Scoring.jsx
│   │   └── Screen3_Roadmap.jsx
│   │
│   ├── utils/
│   │   └── scoreEngine.js
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── .env
├── package.json
└── README.md
```

---

## 🛠️ Installation

Clone the repository

```bash
git clone <repository-url>
cd skillroute
```

Install dependencies

```bash
npm install
```

Create a `.env` file

```env
VITE_ANTHROPIC_API_KEY=your_api_key_here
```

Start the development server

```bash
npm run dev
```

---

## 🌱 Current Focus

SkillRoute is currently designed for **Northeast India**, providing recommendations tailored to regional opportunities such as:

* 🍄 Mushroom Farming
* 🐟 Fish Farming
* 🎍 Bamboo Products
* 🧵 Eri Silk
* 🌰 Areca Nut Processing
* 🏠 Home Tuition
* 🧺 Handicrafts
* 📱 Digital Services

The architecture is designed to scale across India with region-specific datasets.

---

## ⚠️ Income Disclaimer

Income projections are **estimates** based on typical market conditions and user inputs.

Actual earnings may vary depending on execution, local demand, investment, competition, and other external factors.

---

## 🔮 Future Roadmap

* Voice-based onboarding in regional languages
* Government scheme recommendations
* Real-time local market data integration
* Buyer and marketplace discovery
* AI business mentor for ongoing guidance
* Expansion to all Indian states

---

## 🤝 Contributing

Contributions, ideas, and feedback are always welcome. Feel free to fork the repository, create an issue, or submit a pull request.

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 💡 Inspiration

Millions of Indians already possess valuable skills and resources but lack guidance on how to turn them into sustainable income.

SkillRoute was built to bridge that gap—helping people discover practical, personalized self-employment opportunities through AI.

> **"Don't just find a job. Build your own opportunity."**
