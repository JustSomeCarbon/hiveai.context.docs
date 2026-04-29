# Design Specifications

## Core Rules

Public users are always **guests**. Only **admin** can log in (admin UI).

Cart is **frontend-only** (local storage). Server does not store carts.

When a stripe checkout completes, and the user is redirected to the `/checkout-complete` page, the page should showcase all the products the user just purchased, and the local cart should clear and be empty. If the user decides to cancel the stripe checkout session, the user is instead redirected to their `/cart` to edit their cart.

## User Personas

Define the target user groups for your application.

**Example**: We want to target young adults (ages 22–35) who enjoy specialty coffee and value sustainable, artisanal products.

## Theme & Design

Ensure all pages are fully responsive with mobile-first design principles.
Use the listed colors as the main color palette for the web application.

Brand Colors:
    Specify primary and secondary color palette
    **Example**: Plum (#8B5A8D), Off White (#F5F2ED), Cream (#F5F5DC), Copper (#B87333), Charcoal (#36454F), Ink (#111418)

Typography:
    Choose a typographic style that aligns with your brand.
    Options: Modern/Clean, Classic/Elegant, Bold/Strong, Playful/Rounded, Technical/Monospace

Design Mood:
    Define the overall aesthetic and emotional tone.
    Options: Minimal, Bold, Friendly, Professional, Earthy, Luxurious, Vibrant, Subdued

Reference Websites:

- [Site Inspire](https://www.siteinspire.com/)
- [One Page Love](https://onepagelove.com/)
- [Awwwards](https://www.awwwards.com/)

Things to Avoid:
    List design patterns, colors, or styles to exclude.
    **Example**: Avoid overly bright neon colors, cluttered layouts, or generic stock photography.
