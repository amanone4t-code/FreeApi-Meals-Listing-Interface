# Meals Explorer

A React-based meals and recipes listing interface that fetches and displays meal data from the FreeAPI Meals API.

## Features

- **Meals Grid Display** - Browse meals in a responsive card layout
- **Detailed Recipe Modal** - Click any meal to view full instructions and ingredients
- **Category & Origin Tags** - Visual badges showing meal category and cuisine area
- **YouTube Integration** - Direct links to video recipes where available
- **Loading & Error States** - Clean UI handling for async operations
- **Responsive Design** - Works on desktop, tablet, and mobile devices

## Tech Stack

- React 19
- Vite 8
- Tailwind CSS

## API

Uses the FreeAPI public meals endpoint:
```
https://api.freeapi.app/api/v1/public/meals
```

Returns meal data including:
- Meal name, image, and thumbnail
- Category and cuisine area
- Cooking instructions
- Ingredient list (up to 20 items)
- Measurements for each ingredient
- Tags for meal classification
- YouTube video link (if available)
- Source URL (if available)

## Getting Started

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Project Structure

```
src/
  main.jsx    - Application entry point
  App.jsx     - Main application component
  App.css     - Custom styles (includes Tailwind)
index.html    - HTML entry point
```

## Components

All components are contained within `App.jsx`:
- **Header** - Application title and tagline
- **MealCard** - Individual meal display card
- **MealModal** - Full recipe detail overlay
- **LoadingState** - Loading spinner
- **ErrorState** - Error display with retry button

## Usage

1. The app automatically fetches meals on load
2. Scroll through the grid of meal cards
3. Click any card to open the detailed recipe modal
4. View ingredients, instructions, and external links
5. Click outside the modal or the X button to close
