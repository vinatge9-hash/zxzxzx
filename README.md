# Apex Gym Website - Readme

This project contains a three-page gym website built with Tailwind CSS via CDN. It follows the provided design system and is ready to deploy.

What’s included
- index.html: Home page with hero, programs, membership plans, testimonials, and footer.
- about.html: About section with trainer bios and amenities.
- contact.html: Contact form and location/map placeholder.
- README.md: This documentation file.

Key implementation notes
- Tailwind CSS only: All styling uses Tailwind utility classes. Background images are set via inline style attributes to satisfy the required hero background feature.
- Fonts: Typography is implemented with category-appropriate fonts using Tailwind arbitrary values (e.g., font-[Oswald], font-[Roboto]). These will be loaded/processed by the hosting environment as configured.
- Accessibility: Images include descriptive alt attributes; semantic HTML is used (header, nav, main, section, footer).
- Internal linking: All pages link to each other (Home, About, Contact).

How to run
- Open the HTML files directly in a browser or serve via a simple HTTP server.
- No build step required.

Customization tips
- Replace placeholder images with real assets by changing the src placeholders or the https://images.unsplash.com/photo-1756758766177-b1213e59c1ae?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3ODkyNDZ8MHwxfHNlYXJjaHw4fHwuLi58ZW58MHwwfHx8MTc1ODcxOTUyNXww&ixlib=rb-4.1.0&q=80&w=1080 tokens.
- Adjust content to fit your brand voice and local needs.
