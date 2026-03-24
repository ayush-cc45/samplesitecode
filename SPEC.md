# Cafe Branding Website Specification

## 1. Project Overview

**Project Name:** Velvet Bean Cafe
**Project Type:** Single-page website with smooth section navigation
**Core Functionality:** Premium cafe branding website showcasing the cafe's identity, menu, gallery, and contact information with immersive 3D and animation effects
**Target Users:** Cafe visitors, potential customers, coffee enthusiasts

---

## 2. UI/UX Specification

### Layout Structure

**Page Sections (Single Page with Smooth Scroll):**
1. Navigation (Sticky)
2. Hero Section with 3D Animation
3. Featured Menu Section
4. About Us Section
5. Gallery Section
6. Testimonials Section
7. Contact Section
8. Footer

**Responsive Breakpoints:**
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

### Visual Design

**Color Palette:**
- Primary Background: `#0a0a0a` (Rich Black)
- Secondary Background: `#111111` (Near Black)
- Primary Accent: `#22c55e` (Vibrant Green)
- Secondary Accent: `#16a34a` (Dark Green)
- Neon Accent: `#4ade80` (Bright Green)
- Text Primary: `#ffffff` (White)
- Text Secondary: `#a1a1aa` (Gray)
- Text Muted: `#71717a` (Dark Gray)

**Typography:**
- Headings: "Playfair Display", serif (Elegant, premium feel)
- Body: "Outfit", sans-serif (Modern, clean)
- Accent: "Cormorant Garamond", serif (For quotes/highlights)
- H1: 64px (desktop), 40px (mobile)
- H2: 48px (desktop), 32px (mobile)
- H3: 24px (desktop), 20px (mobile)
- Body: 16px
- Small: 14px

**Spacing System:**
- Section padding: 120px vertical (desktop), 80px (mobile)
- Container max-width: 1280px
- Grid gap: 32px (desktop), 24px (mobile)

**Visual Effects:**
- Green glow: `0 0 30px rgba(34, 197, 94, 0.3)`
- Subtle gradient overlays
- Glass-morphism cards: `backdrop-filter: blur(10px)`
- Smooth transitions: 0.3s ease

### Components

**Navigation:**
- Fixed position, blur background
- Logo on left, nav links center, CTA button right
- Mobile: Hamburger menu with slide-in drawer
- Active state: Green underline with glow
- Hover: Text color transition to green

**Hero Section:**
- Full viewport height
- 3D coffee cup (Three.js) floating/rotating
- Large heading with gradient text effect
- Subtext with fade-in
- Two CTA buttons with glow effects
- Particle/sparkle background effect

**Buttons:**
- Primary: Green background, black text
- Secondary: Transparent with green border
- Hover: Scale up (1.05), glow intensify
- Border radius: 8px
- Padding: 16px 32px

**Cards:**
- Dark background with subtle border
- Hover: Lift effect with green glow
- Border radius: 16px

**Gallery:**
- CSS Grid layout
- Hover: Scale up, overlay with view icon
- Smooth zoom effect

**Testimonials:**
- Carousel-style cards
- Quote marks with accent color
- Customer photo, name, rating

**Contact Section:**
- Two-column layout (info + map)
- Contact cards with icons
- Google Maps embed
- "Get Directions" button

---

## 3. Functionality Specification

### Core Features

**3D Animation (Three.js):**
- Coffee cup model with steam effect
- Gentle rotation and floating animation
- Optimized for performance (low poly, simple materials)
- Responsive canvas sizing

**GSAP Animations:**
- Hero text fade-in and slide up
- Section scroll-triggered animations
- Staggered menu items reveal
- Smooth parallax on scroll
- Floating elements animation

**Navigation:**
- Smooth scroll to sections
- Active section highlighting
- Sticky on scroll with background blur
- Mobile menu toggle

**Gallery:**
- Grid layout with hover zoom
- Lazy loading for images

**Contact:**
- WhatsApp floating button
- Social media links (Instagram, Facebook)
- Email, phone, address display
- Google Maps embed

### User Interactions

- Smooth scroll between sections
- Hover effects on all interactive elements
- Button click feedback
- Mobile menu toggle
- Gallery image zoom on hover
- Scroll-triggered animations

### Edge Cases

- Graceful fallback if Three.js fails to load
- Responsive 3D canvas sizing
- Touch-friendly mobile interactions
- Accessible color contrast

---

## 4. Acceptance Criteria

1. ✓ Homepage loads with animated 3D coffee cup
2. ✓ Navigation is sticky and all links work
3. ✓ All sections visible with proper styling
4. ✓ Green glow effects visible on hover states
5. ✓ Mobile responsive at all breakpoints
6. ✓ Smooth scroll animations work
7. ✓ Gallery grid displays with hover effects
8. ✓ Contact section shows map, info, and buttons
9. ✓ WhatsApp button visible and functional
10. ✓ All fonts load correctly

---

## 5. Technical Implementation

**Libraries:**
- Tailwind CSS (CDN)
- Three.js (CDN)
- GSAP (CDN)
- Google Fonts

**File Structure:**
- Single index.html file with inline styles and scripts

**Performance:**
- Lazy load images with loading="lazy"
- Optimized Three.js renderer settings
- CSS animations over JS where possible