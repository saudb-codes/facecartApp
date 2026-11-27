# Face Cart – AI-Powered Skincare Application

## Project Overview

Face Cart is an AI-powered skincare shopping validator developed as a team-based hackathon project. The application helps users build personalized, budget-friendly skincare routines while checking for potential ingredient conflicts.

The application combines artificial intelligence with a deterministic rules engine to recommend compatible skincare products based on user preferences, skin concerns, allergies, and budget.

Face Cart is an educational application, not a medical diagnosis tool or an online store.

## Project Objectives

- Help users make informed skincare purchasing decisions.
- Identify potential ingredient conflicts between products.
- Generate personalized skincare routines based on user preferences.
- Optimize product recommendations based on budget.
- Combine AI capabilities with rule-based product validation.

## My Contributions

As a member of the development team, I contributed to:

- Integrating the OpenAI API into the application.
- Working on ingredient compatibility and product validation logic.
- Collaborating with teammates to develop application functionality.
- Learning and working with React and TypeScript.
- Troubleshooting technical issues during development.

## Features

- Personalized skincare intake questionnaire
- Optional photo analysis
- AI-generated skin context profiles
- Three personalized treatment strategies
- Deterministic compatibility scoring engine
- Ingredient conflict detection
- AM/PM skincare routines
- Shopping cart with external purchase links
- Existing product compatibility checking
- Allergy filtering
- Budget optimization
- High contrast accessibility mode
- Local storage without requiring user accounts

## Technologies Used

- **Frontend:** React, Vite, TypeScript, Tailwind CSS, React Router
- **Backend:** Node.js, Express, TypeScript
- **Artificial Intelligence:** OpenAI Responses API
- **Validation:** Zod and structured outputs
- **Data:** Local JSON files
- **State Management:** localStorage
- **Version Control:** Git and GitHub

## System Architecture

The application separates AI-generated insights from deterministic product validation.

```
User Input
    |
    v
OpenAI API
    |
    v
Skin Profile and Strategy
    |
    v
Deterministic Rules Engine
    |
    v
Validated Shopping Cart
    |
    v
External Purchase Links
```

AI is used for intake question generation, profile extraction, and treatment strategy selection.

The deterministic engine handles product selection, compatibility scoring, conflict checking, budget optimization, and cart validation.

## Challenges and Solutions

One challenge during development was integrating artificial intelligence while maintaining consistent product recommendations. The application separates AI-generated user profiles from deterministic product validation to address this issue.

Another challenge was learning and working with React and TypeScript while collaborating with teammates during the hackathon.

Working within a limited development period required communication, adaptability, and effective teamwork.

## Project Screenshots

### 1. Application Homepage

The application introduces users to the skincare shopping validation process.

![Application Homepage](facecart-homepage.png)

### 2. Personalized Recommendations

The application provides personalized skincare strategies based on user inputs and preferences.

![Personalized Recommendations](facecart-recommendations.png)

### 3. Shopping Cart

The validated shopping cart displays selected skincare products and compatibility information.

![Shopping Cart](facecart-cart.png)

## Quick Start

Install dependencies:

```bash
npm install
```

Create the environment configuration:

```bash
cp backend/.env.example backend/.env
```

Add your own OpenAI API key to the environment file if needed.

Start the application:

```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend API: http://localhost:5000

The application also supports a deterministic fallback when an OpenAI API key is unavailable.

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| OPENAI_API_KEY | None | OpenAI API key |
| OPENAI_TEXT_MODEL | gpt-4o-mini | Text analysis model |
| OPENAI_VISION_MODEL | gpt-4o | Photo analysis model |
| PORT | 5000 | Backend port |

## Available Scripts

| Command | Description |
|---|---|
| npm run dev | Run frontend and backend |
| npm run build | Build for production |
| npm run start | Start production application |
| cd backend && npm test | Run Jest tests |

## What I Learned

Through this project, I gained practical experience in:

- Integrating AI APIs into full-stack applications.
- Working with React, TypeScript, and Node.js.
- Understanding rule-based validation systems.
- Combining AI-generated insights with deterministic logic.
- Collaborating with teammates using Git and GitHub.
- Solving technical problems under time constraints.
- Adapting to unfamiliar technologies.

This hackathon helped me strengthen my technical skills, teamwork, and interest in full-stack and backend software development.

## Project Credits

Face Cart was developed collaboratively as a team-based hackathon project.

**Contributor:** Saud Bin Abood Bazaher

Computer Science | University of Illinois Chicago

[GitHub Profile](https://github.com/saudb-codes)
