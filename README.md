# Strapstro

A full-stack fake store built with Strapi and Astro. It is a school project, so nothing can actually be bought.

- `backend/`: a Strapi CMS with two content types, products (title, price, description, image, rating, category) and categories (name, slug).
- `frontend/`: an Astro site that reads the products from the Strapi API. It has a product list with a filter, category pages, product detail pages with previous / next navigation and an about page.
