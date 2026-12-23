# Cafe_game

A cosy café game: customers ask for drinks, and you make each one by hand. The order you pour things in matters.

This first prototype has four drinks (espresso, latte, cappuccino, latte macchiato) and three processes (pull a shot, froth milk, pour).

Each day has three parts: learn the new recipes, serve five customers from memory, then review every recipe you know.

## Play

Open `index.html` in a browser. There is nothing to install or build.

## How it fits together

Everything is in `index.html`. Recipes are the `R` object near the top of the script; scoring is in `judge()`. `LESSONS` sets which drinks are taught on which day.
