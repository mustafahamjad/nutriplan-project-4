# nutriplan-project-4
NutriPlan is a React-based meal planning and nutrition app. Users can search recipes (from a local curated library plus a live TheMealDB API integration for real-time results), filter by diet and cuisine, view detailed nutrition breakdowns, plan meals on a weekly calendar, and auto-generate a grocery list. It also shows real-time weather 
# NutriPlan

A meal planning & nutrition app built with React + Vite.

## Features
- Recipe search with diet/cuisine filters (local library)
- Live recipe search via TheMealDB API (real-time, no key needed)
- Real-time weather via Open-Meteo API with meal suggestions
- Recipe detail pages with nutrition charts and real dish photos
- Weekly meal planner + auto-generated grocery list
- Favorites (saved in localStorage)
- Fully responsive UI (desktop top-nav, mobile bottom-nav)
- Loading and error states handled gracefully throughout

## Tech Stack
React 18, Vite, Tailwind CSS, Recharts, React Router

## APIs Used
- **TheMealDB** — https://www.themealdb.com/api.php (recipes, no key required)
- **Open-Meteo** — https://open-meteo.com (weather, no key required)

## Run locally
\`\`\`bash
npm install
npm run dev
\`\`\`

## Build
\`\`\`bash
npm run build
npm run preview   # test the production build locally
\`\`\`

## Deploy
This is a static Vite app — works out of the box on Vercel or Netlify.

- **Vercel:** Framework Preset: Vite, Build Command: `npm run build`, Output Directory: `dist`
- **Netlify:** Base directory: `nutriplan` (if nested), Build command: `npm run build`, Publish directory: `dist` — `netlify.toml` and `public/_redirects` are already included for SPA routing.

## Project Structure
\`\`\`
src/
  components/common/   Navbar, Footer, shared UI primitives
  context/              AppContext — favorites, meal plan, grocery state
  data/                 Local recipe dataset
  features/
    recipes/            RecipeCard, FilterPanel
    nutrition/           NutritionChart
    planner/              WeeklyCalendar, RecipePickerModal
    grocery/               GroceryTicket
    weather/                WeatherWidget
  hooks/                useLocalStorage
  pages/                Home, Search, RecipeDetail, Planner, GroceryList, DietPlans
  services/             recipeService, weatherService, mapService, imageService
\`\`\`
