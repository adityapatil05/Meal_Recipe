# Meal Recipe Explorer

A responsive recipe discovery app for searching meals, browsing by cuisine, and exploring ingredients and cooking instructions. Recipe data and images are provided by [TheMealDB](https://www.themealdb.com/).

**Live demo:** [Meal Recipe Explorer](https://adityapatil05.github.io/Meal_Recipe/)

![Meal Recipe Explorer homepage](docs/screenshots/home.png)

## Features

- Search meals by name or browse recipes by cuisine
- View recipe images, category, cuisine, ingredients, measurements, and instructions
- Watch an embedded recipe video when one is available
- Responsive layout with keyboard-accessible recipe cards
- Vegetarian and non-vegetarian indicators based on meal details; check ingredients and instructions for dietary requirements

## Built With

- HTML5, CSS3, and JavaScript
- Bootstrap
- TheMealDB API

## Run Locally

No package installation or build step is required. Clone the repository and serve the project directory with a local web server:

```bash
git clone https://github.com/adityapatil05/Meal_Recipe.git
cd Meal_Recipe
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser. You can also use VS Code Live Server. An internet connection is required to load recipe data and images from TheMealDB.

## Project Files

```text
Meal_Recipe/
├── index.html          # App markup, styles, and client-side logic
├── bootstrap.min.css   # Bootstrap stylesheet
├── Aditya.jpg          # Creator profile image
└── README.md
```

## Data Source

The app uses TheMealDB's public API to search meals, filter by cuisine, and retrieve recipe details. Availability of recipes and optional video links depends on the API response.

## Author

Aditya Mhatarmare

- [GitHub](https://github.com/adityapatil05)
- [LinkedIn](https://linkedin.com/in/aditya-mhatarmare0101)
