# ShopEase – E-Commerce Store

A responsive e-commerce web application built with HTML5, CSS3 and vanilla JavaScript.

ShopEase allows users to browse products, search and filter categories, manage shopping carts, calculate order totals and simulate checkout.

Product information is retrieved dynamically from FakeStoreAPI, while browser localStorage preserves shopping cart data between page reloads.

**Live Demo:** [Explore ShopEase](https://bawumia23.github.io/ecommerce-store/)

**Developer:** [Tajudeen Bawumia](https://tajudeen-nextjs-portfolio.vercel.app/)

---

## Project Preview

![ShopEase E-Commerce Application](screenshots/shopease.jpg)

## Project Overview

ShopEase demonstrates the development of an interactive online shopping experience using core frontend technologies.

The application combines a responsive product catalogue, external API integration, shopping cart management and simulated checkout functionality.

## Features

### Product Catalogue
- Retrieves product information from FakeStoreAPI.
- Displays product images, names, prices, categories and ratings.
- Dynamically renders product cards.
- Handles API loading and error states.

### Search and Filtering
- Search products by name or category.
- Filter products by category.
- Supports All Products, Electronics, Jewelry, Men's Clothing and Women's Clothing.

### Shopping Cart
- Add products to the shopping cart.
- Increase and decrease product quantities.
- Remove products from the cart.
- Display the total number of cart items.
- Automatically update shopping cart calculations.
- Preserve cart information using localStorage.

### Shopping Calculations
- Calculate product subtotals.
- Apply 10% sales tax.
- Apply a fixed $5.00 shipping fee when the cart contains products.
- Calculate the final order total automatically.

### Checkout
- Interactive checkout confirmation modal.
- Simulated order completion.
- Automatic cart clearing after checkout.

### Responsive Design
- Mobile-friendly interface.
- Responsive product grid.
- Interactive buttons and transitions.
- Slide-out shopping cart drawer.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure |
| CSS3 | Styling and responsive layouts |
| JavaScript ES6+ | Application logic and interactivity |
| Fetch API | Retrieving external product data |
| Async/Await | Asynchronous API requests |
| FakeStoreAPI | Product data source |
| localStorage | Shopping cart persistence |
| Git and GitHub | Version control |

## API Integration

ShopEase retrieves product information from FakeStoreAPI.

**API Endpoint:**

https://fakestoreapi.com/products

The application uses JavaScript Fetch API and async/await to retrieve and display product information dynamically.

## Project Structure

```text
ecommerce-store/
├── index.html
├── style.css
├── script.js
├── screenshots/
│   └── shopease.jpg
└── README.md
```

## Getting Started

Follow these instructions to run ShopEase locally.

### Prerequisites

- A modern web browser.
- Python 3 or another local development server.
- An internet connection to retrieve products from FakeStoreAPI.

### 1. Clone the Repository

```bash
git clone https://github.com/bawumia23/ecommerce-store.git
```

### 2. Navigate to the Project Directory

```bash
cd ecommerce-store
```

### 3. Start a Local Development Server

```bash
python3 -m http.server 8000
```

### 4. Open the Application

Visit:

http://localhost:8000

You can now explore the ShopEase storefront.

## Testing

The following functionality has been manually tested:

- [x] Product loading from FakeStoreAPI.
- [x] Product search.
- [x] Category filtering.
- [x] Adding products to the cart.
- [x] Increasing and decreasing quantities.
- [x] Removing products.
- [x] Cart item count updates.
- [x] Subtotal, tax, shipping and total calculations.
- [x] Shopping cart persistence after page refresh.
- [x] Checkout confirmation modal.
- [x] Responsive application layout.

JavaScript syntax can be checked using:

```bash
node --check script.js
```

## Shopping Calculation Rules

| Item | Calculation |
|---|---|
| Subtotal | Sum of product prices multiplied by quantities |
| Tax | 10% of subtotal |
| Shipping | $5.00 when cart is not empty |
| Total | Subtotal + Tax + Shipping |

**Currency:** USD ($)

## Important Notice

ShopEase is an educational portfolio project developed to demonstrate frontend development and JavaScript programming skills.

The checkout process is simulated. The application does not process real payments, collect payment information or submit actual orders.

## Learning Objectives

This project demonstrates practical experience with:

- DOM manipulation.
- JavaScript event handling.
- Arrays and objects.
- Array methods such as filter(), find() and reduce().
- Asynchronous JavaScript.
- REST API integration.
- Fetch API and error handling.
- Browser localStorage.
- Dynamic UI rendering.
- Shopping cart state management.
- Responsive web design.

## Author

**Tajudeen Bawumia**

Software Engineering Student | Backend Specialisation | Aspiring Full-Stack Developer

- **Portfolio:** https://tajudeen-nextjs-portfolio.vercel.app/
- **GitHub:** https://github.com/bawumia23
- **LinkedIn:** https://www.linkedin.com/in/adamu-tajudeen-bawumia-557a3876/

## Project Use

This project was developed for educational and portfolio purposes. You are welcome to explore the source code and learn from its implementation.

---

*Build. Learn. Innovate.*
