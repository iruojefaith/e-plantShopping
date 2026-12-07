# e-plantShopping — Paradise Nursery Shopping Application

Welcome to the **e-plantShopping** repository! This project is the **Paradise Nursery Shopping Application**, an interactive React and Redux Toolkit web application built for browsing and purchasing household plants online.

## Project Overview
**e-plantShopping (Paradise Nursery)** provides customers with a smooth plant-shopping experience, from an inviting landing page to dynamic cart management:

- **Landing Page (`App.jsx`, `AboutUs.jsx`, `App.css`):** Introduces Paradise Nursery with a greenhouse background image, company overview, and a **Get Started** button.
- **Product Listing (`ProductList.jsx`):** Displays 18 unique houseplants grouped into 3 categories (*Air Purifying Plants*, *Aromatic Fragrant Plants*, and *Low Maintenance Plants*), complete with thumbnails, descriptions, unit prices, and **Add to Cart** buttons that disable once added.
- **Navigation Bar:** Persists across both the Product Listing and Shopping Cart views with links to **Home**, **Plants**, and **Cart**, including a live cart item counter.
- **Shopping Cart (`CartItem.jsx`):** Shows item thumbnails, names, unit prices, item subtotals, total cart cost, increment/decrement quantity buttons, delete buttons, a **Continue Shopping** button, and a **Checkout** (*Coming Soon*) button.
- **State Management (`CartSlice.jsx`, `store.js`):** Powered by Redux Toolkit slices to manage cart items and quantities globally.

## Technologies Used
- React
- Redux Toolkit (`@reduxjs/toolkit`, `react-redux`)
- Vite
- CSS3

## How to Run Locally
1. Clone the **e-plantShopping** repository and navigate into the folder:
   ```bash
   cd e-plantShopping