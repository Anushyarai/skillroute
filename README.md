# SkillRoute AI 🇮🇳
### India's Self-Employment Decision Engine

> "Google Maps helps you find places. SkillRoute helps you find your fastest path to income."

## What is SkillRoute?

SkillRoute is an AI-powered platform that helps people in Northeast India 
discover the fastest path to self-employment using their existing skills, 
assets, and resources.

Instead of helping users find jobs, SkillRoute helps them **create income**.

---

## How It Works

1. User enters: Skills, Assets, Location, Available Time
2. AI calculates **Opportunity Score™** for 30+ self-employment paths
3. Returns: Best opportunity, startup cost, income forecast, 30-day roadmap

---

## Opportunity Score™ Formula

Score = 30% Skill Match
      + 25% Asset Match
      + 20% Local Demand
      + 10% Time Fit
      + 10% Startup Cost
      +  5% Risk Level

---

## Tech Stack

- React + Vite
- Tailwind CSS
- Anthropic API (claude-sonnet-4-6)

---

## File Structure

skillroute/
├── src/
│   ├── data/
│   │   └── opportunities.js       # Curated NE India dataset
│   ├── components/
│   │   ├── Screen1_Onboarding.jsx # Step 1: User input form
│   │   ├── Screen2_Scoring.jsx    # Step 2: Opportunity scores
│   │   └── Screen3_Roadmap.jsx    # Step 3: Roadmap + ₹100 challenge
│   ├── utils/
│   │   └── scoreEngine.js         # Scoring formula logic
│   ├── App.jsx
│   └── main.jsx

---

## Setup

npm install

Create .env file:
VITE_ANTHROPIC_API_KEY=your_key_here

npm run dev

---

## Income Disclaimer

Income projections are estimates based on typical market conditions 
and user assumptions. Actual earnings depend on execution, demand, 
competition, and local factors.

---
