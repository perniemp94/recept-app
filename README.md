
# Recipe App

A recipe app for students who want quick, cheap meals.

## Vision

Students often have little time, a small budget and a half-empty fridge. This app helps them find a recipe that fits, and follow it without getting lost.

**Who it's for:** students who cook for themselves, often for the first time.

**What users can do:**

- Search recipes by name or ingredient
- Filter recipes by cooking time (under 15, 30 or 60 minutes) and price per portion
- Save favourite recipes and find them again later
- Open a recipe and follow it step by step, one step at a time
- Change the number of portions and see the ingredient amounts update

**Out of scope:**

- User accounts and login
- A backend or database: recipes come from a local JSON file, and favourites are saved in the browser
- Adding or editing recipes in the app

## Tech stack

- React with Vite
- CSS modules for styling
- Recipe data in `src/data/recipes.json`

## Definition of done

An issue is done when:

- The feature works in the latest versions of Chrome and Firefox
- The layout works on both mobile and desktop
- The code has been reviewed by another team member in a pull request
