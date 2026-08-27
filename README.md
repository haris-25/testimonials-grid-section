# Frontend Mentor - Testimonials Grid Section Solution

This is a solution to the Testimonials grid section challenge on Frontend Mentor. Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Overview

### The Challenge

Users should be able to:

- View the optimal layout for the testimonials grid depending on their device's screen size (asymmetric grid layout on desktop, vertically stacked cards on mobile)
- See proper card background colors, text contrast, and decorative quotation vector patterns

### Links

- **Live Site URL:** [https://testimonialss-grid-sectionn.netlify.app/](https://testimonialss-grid-sectionn.netlify.app/)
- **Solution URL:** [https://github.com/haris-25/testimonials-grid-section](https://github.com/haris-25/testimonials-grid-section)

## My Process

### Built With

- Semantic HTML5 markup (`<main>`, `<article>`, structured wrappers)
- CSS custom styling & reset (`box-sizing: border-box`)
- CSS Grid (`grid-template-areas` and `grid-template-columns`) for complex asymmetric card placement
- CSS Flexbox for author avatar and text row alignment
- Absolute positioning for decorative background pattern placement (`.quotation-bg`)
- Media queries for mobile viewport adjustments

### What I Learned

This project provided advanced hands-on practice with CSS Grid template areas and managing complex multi-item layouts:

* Structuring an asymmetric 4-column grid layout with named grid areas:
```css
#testimonial-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-areas: 
    "testimonial1 testimonial1 testimonial2 testimonial5" 
    "testimonial3 testimonial4 testimonial4 testimonial5";
  gap: 2vw;
}
```
Positioning decorative SVG elements absolutely inside relative container cards:
```css
#testimonial1 {
  position: relative;
}

.quotation-bg {
  position: absolute;
  right: 10%;
  top: 0;
  height: 08vw;
}
```
