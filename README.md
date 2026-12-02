# NutriGuide — Food & Nutrition Guide

A responsive React + Express starter for a food knowledge platform. It includes USDA FoodData Central search and nutrient records, food comparisons, local favourites/preferences, a simple daily food log, serving scaling, and an optional OpenAI-powered nutrition Q&A assistant.

## Requirements
- Node.js 18+
- USDA FoodData Central API key (a `DEMO_KEY` is used by default for initial testing; it has stricter limits)
- Optional OpenAI API key to enable the live AI assistant

## Run locally
1. Extract this folder.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Add your API keys to `.env`.
5. Run `npm run dev`.
6. Open the Vite URL shown in the terminal (usually `http://localhost:5173`).

The Express API runs on port 5050. Vite proxies `/api` requests to it.

## Data and accuracy
- Food search and nutrient detail endpoints use USDA FoodData Central.
- The app shows the selected database record's description, data type, source link and nutrients. Entries may represent raw, cooked, branded or prepared foods; inspect the exact entry.
- Nutrient values are shown per 100 g from the selected USDA record and scaled to the user's chosen gram quantity.
- An em dash means the selected USDA record does not provide that nutrient. Do not interpret missing values as zero.
- Serving quantities in this starter use grams for consistent scaling. USDA household measures and food-specific serving weights should be added before presenting them as verified portions.
- The homepage's popular category shortcuts are search prompts, not a complete curated food taxonomy.
- Benefits, disadvantages, allergy warnings and disease-specific suitability should be generated only through a carefully reviewed evidence-backed knowledge layer. This starter deliberately does not invent those claims.

## AI assistant
The assistant is disabled until `OPENAI_API_KEY` is configured. The key is used only by the Express server and is never sent to the browser. The system prompt frames responses as general nutrition education, not diagnosis or treatment. Review model output and add retrieval/citations from vetted sources before production use.

## Before production
- Add authentication and a database (e.g. PostgreSQL) for account-level preferences and synced favourites.
- Add rate limiting, request validation, API-key rotation, logging and monitoring.
- Add caching for USDA lookups and robust handling for rate limits.
- Add Indian Food Composition Tables (IFCT) data/licensing and a source-aware resolver for Indian recipes.
- Add evidence-reviewed content for health benefits, disadvantages, allergens, interactions and food safety.
- Add age/sex/activity-aware nutrient reference values with clear source, population and date; do not give individualized medical targets by default.
- Add tests, accessibility review, SEO metadata/social cards, privacy policy and deployment configuration.
- Never use the AI model to fabricate nutrient values. Nutrient facts should come from structured, traceable database records.


## Free deployment (GitHub + Render)

This project is configured to deploy as one full-stack Render Web Service. Render builds the React client into `dist/`; Express serves that build and the `/api` endpoints from the same public URL.

1. Create a GitHub repository and upload the contents of this folder (do not upload `.env` or API keys).
2. In Render, choose **New → Web Service**, connect the GitHub repository, and choose the **Free** instance.
3. Set **Build Command** to `npm install && npm run build`.
4. Set **Start Command** to `npm start`.
5. Add an environment variable named `USDA_API_KEY` with your USDA FoodData Central API key. The app can initially run with its built-in `DEMO_KEY`, but that has stricter limits.
6. Optionally add `OPENAI_API_KEY` to enable the AI assistant. Keep both keys in Render Environment settings, never in GitHub.
7. Deploy. Render will show the public `https://<service-name>.onrender.com` URL when the build succeeds.

Free Render web services sleep after 15 minutes without traffic and may take about a minute to wake up. Free service files are ephemeral, so this starter's browser-local favourites/history are not shared across devices.
