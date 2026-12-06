# Crave — Food Delivery Website

**Capstone Project | Web Dev I Lab Assignment 5**  
**Student:** Rahul Pokhariyal

## Theme
Food Delivery App

## Description
Crave is a responsive, static food-delivery landing page concept. It follows the Food Delivery App theme in the assignment PDF and presents a restaurant discovery experience with a warm, editorial visual style.

## Sections implemented
- Sticky header with brand, primary navigation and skip-to-content link
- Hero banner with call-to-action and delivery highlights
- Food category cards
- Featured restaurant cards with ratings, tags and delivery details
- Restaurant filter chips (visual-only, as permitted by the assignment)
- Promotional offer cards
- Three-step “How it works” section
- Customer testimonials and rating summary
- Contact/newsletter form with labels and required fields
- Footer with contact links and social links

## Technologies
- HTML5 semantic elements (`header`, `nav`, `main`, `section`, `article`, `form`, `footer`)
- CSS3 custom properties, Flexbox, CSS Grid, transitions, hover states and keyframe animation
- No JavaScript or frontend framework is used.

## Responsive breakpoints
- Large desktop: 1440px and above
- Desktop: 1024px–1439px
- Tablet: 769px–1023px
- Small tablet/mobile: 561px–768px
- Mobile: 560px and below

At 768px and below, the main content layouts stack into a single column where appropriate. Category and restaurant grids adapt to smaller screens.

## Layout techniques
- Flexbox for header, navigation, alignment, footer and metadata rows
- CSS Grid for hero, category, restaurant, offer, process and testimonial layouts
- CSS variables in `:root` for colors, typography and shared design values

## Images
The `images/` folder contains locally stored SVG illustrations used by the page. Each image includes descriptive alternative text in the HTML.

## How to run locally
1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. No build tools, package installation or server are required.

## GitHub Pages (optional)
After pushing the repository to GitHub, open **Settings → Pages**, choose the `main` branch and `/ (root)` folder, then save. GitHub will provide the published website URL.

## Notes
- The restaurant filters and save buttons are presentation-only UI controls because the assignment requires a static HTML/CSS site and does not require JavaScript.
- The contact form uses a `mailto:` action as a simple static-site fallback. It does not store submissions on a server.
- Restaurant names, ratings, delivery times and offers are sample content for this academic UI project.
