# Face Cart – AI-Powered Skincare Application

## Project Overview

Face Cart is an AI-powered skincare shopping validator developed as a team-based hackathon project. The application helps users build personalized, budget-friendly skincare routines while identifying potential ingredient conflicts.

The application combines artificial intelligence with a deterministic rules engine to recommend compatible skincare products based on user preferences, skin concerns, allergies, and budget.

Face Cart is an educational shopping support application, not a medical diagnosis tool or an online store.

## Project Objectives

- Help users make informed skincare purchasing decisions.
- Identify potential ingredient conflicts between products.
- Generate personalized skincare routines.
- Optimize product recommendations based on budget.
- Combine artificial intelligence with rule-based product validation.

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
- Three personalized skincare strategies
- Deterministic compatibility scoring engine
- Ingredient conflict detection
- AM/PM skincare routines
- Shopping cart with external purchase links
- Existing product compatibility checking
- Allergy filtering
- Budget optimization
- Refill predictor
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

AI is used for intake question generation, profile extraction, and strategy selection.

The deterministic rules engine handles product selection, compatibility scoring, ingredient conflict checking, budget optimization, and cart validation.

## Challenges and Solutions

One challenge during development was integrating artificial intelligence while maintaining consistent product recommendations. Our team addressed this by separating AI-generated user profiles from deterministic product validation.

Another challenge was working with React and TypeScript while developing the application within a limited hackathon timeframe. Collaborating with teammates helped me adapt to unfamiliar technologies and improve my technical problem-solving skills.

## Project Screenshots

### 1. Application Homepage

The homepage allows users to describe their skincare concerns and optionally upload a photo to begin the personalized skincare shopping process.

[Application Homepage](https://github.com/saudb-codes/facecartApp/blob/main/Screenshot%202026-11-27%20113833.png)

### 2. Personalized Questionnaire

The application asks users a series of questions to gather additional information about their skin, including potential ingredient allergies.

[Personalized Questionnaire](https://github.com/saudb-codes/facecartApp/blob/main/Screenshot%202026-11-27%20113900.png)

### 3. Skin Context Profile

The application generates a personalized profile displaying primary concerns, potential triggers, sensitivity information, oil production, and an analysis confidence score.

[Skin Context Profile](https://github.com/saudb-codes/facecartApp/blob/main/Screenshot%202026-11-27%20113915.png)

### 4. Personalized Skincare Strategies

Users can compare three different skincare strategies based on product previews, compatibility scores, estimated costs, and application-generated risk levels.

[Personalized Skincare Strategies](https://github.com/saudb-codes/facecartApp/blob/main/Screenshot%202026-11-27%20113928.png)

[Video Demonstration]( https://lnkd.in/gCj54swt)

## Quick Start

Install all dependencies:

```bash
npm install
```

Create the environment configuration file:

```bash
cp backend/.env.example backend/.env
```

Add your own OpenAI API key to the environment file if needed.

Start the frontend and backend:

```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend API: http://localhost:5000

The application supports a deterministic fallback when an OpenAI API key is unavailable.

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
| npm run build | Build application for production |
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

This hackathon helped me strengthen my technical skills, improve my teamwork abilities, and develop my interest in full-stack and backend software development.

## Project Credits

Face Cart was developed collaboratively as a team-based hackathon project.

**Contributor:** Saud Bin Abood Bazaher

Computer Science | University of Illinois Chicago

[GitHub Profile](https://github.com/saudb-codes)
