E-Commerce Storefront

A multi-page e-commerce storefront built in vanilla JavaScript with no frameworks.

## Overview

A fully functional frontend shopping experience built from scratch using core web technologies — no React, no jQuery, no shortcuts. Every feature is implemented with raw JavaScript, DOM manipulation, and browser APIs.

## Features

- Dynamic product catalog rendered via JavaScript DOM manipulation
- Persistent shopping cart using localStorage — survives page refresh and navigation
- Quantity controls (increment/decrement) with live total calculation
- Item removal from cart
- Live cart item counter synced across all pages
- Multi-page architecture (Home, Shop, Cart)
- Responsive layout with CSS

## Pages

| Page | Description |
|---|---|
| index.html | Landing page with hero section and featured products |
| shop.html | Full product catalog |
| cart.html | Cart management with quantity controls and order total |

## Tech Stack

- JavaScript (ES6+)
- HTML5
- CSS3

## How to Run

No build step required. Just open index.html in a browser or serve locally:

    # Option 1 — open directly
    open index.html

    # Option 2 — serve locally with Python
    python -m http.server 8000
    # Visit http://localhost:8000
