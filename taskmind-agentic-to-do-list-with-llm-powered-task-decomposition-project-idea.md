# TaskMind — Agentic To-Do List with LLM-Powered Task Decomposition

> **Track:** Agentic AI Engineer   |   **Status:** Approved

## Project Overview

Students and interns often struggle to break down large, vague goals into actionable steps. TaskMind is a web app that accepts a high-level goal from the user and uses an LLM agent (via the free OpenAI or Groq API tier) to automatically decompose it into a prioritised, time-boxed checklist. The agent can also re-plan tasks when the user marks some as blocked or delayed.

Target user: Undergraduate students managing coursework and project deadlines who benefit from AI-assisted planning without needing a premium tool.


## Success Metrics

LLM task decomposition returns a structured list in under 5 seconds on a free-tier API.
All core CRUD operations (create goal, update task, delete task) work without page errors.
App is accessible via a public URL and loads initial UI in under 3 seconds.
Re-plan flow produces a coherent updated task list in at least 8 out of 10 manual test runs.


## End Output

Deployed web app (e.g. on Vercel or Render free tier) + public GitHub repository with README + a 3-minute Loom demo video walkthrough.


## Core Features

Natural-language goal input field that sends the user's goal to an LLM agent for decomposition into sub-tasks.
Editable task list with checkboxes, due dates, and priority labels returned by the agent.
Re-plan button that asks the agent to restructure remaining tasks when the user flags a blocker.
Persistent task storage per user session using browser localStorage or a lightweight backend.
Simple progress bar showing percentage of tasks completed for the current goal.


## Tech Stack

React (Vite) for the frontend; Express.js or Next.js API routes as a thin backend proxy to keep API keys server-side; Groq API (free tier, llama3-8b-8192 model) for LLM calls; localStorage for session persistence; Vercel for deployment.


## Risks

Free-tier API rate limits may throttle requests during testing — mitigation: cache the last LLM response locally and add a manual retry button.
LLM output may not always be valid JSON — mitigation: use a prompt template that explicitly requests JSON and wrap parsing in a try/catch with a fallback message.
Scope creep (e.g. adding user authentication) can eat into build time — mitigation: stick to session-scoped state in week 1–2, only add auth if weeks 3–4 are ahead of schedule.



## Timeline

Week 1: Foundation & LLM Integration — Scaffold the React app, set up the backend proxy route, and make a successful raw LLM call that returns a JSON list of tasks from a hardcoded goal prompt.
Week 2: Core Agent Loop & UI — Build the goal input form, render the LLM-returned task list as an editable checklist UI, and wire up the re-plan agent call when a task is marked as blocked.
Week 3: Persistence & Polish — Add localStorage persistence so tasks survive page refresh, implement the progress bar, and handle error/loading states gracefully in the UI.
Week 4: Deployment & Documentation — Deploy to Vercel, write a clear README with setup instructions and architecture diagram, record the demo video, and fix any bugs found during end-to-end testing.


---

*Generated from [ApexDevs Internship Platform](https://apexdevs.io)*