# iant - Shopping Website Specification

## 1. Project Overview
- **Project Name**: iant
- **Type**: E-commerce Shopping Website
- **Core Functionality**: A modern shopping website with product browsing, shopping cart, and checkout functionality
- **Target Users**: Online shoppers looking for products

## 2. UI/UX Specification

### Layout Structure
- **Header**: Logo (iant), navigation menu, search bar, cart icon with item count
- **Hero Section**: Featured promotional banner with CTA
- **Product Grid**: 4-column grid on desktop, 2 on tablet, 1 on mobile
- **Footer**: Links, newsletter signup, copyright

### Responsive Breakpoints
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

### Visual Design

#### Color Palette
- **Primary**: #1a1a2e (Deep Navy)
- **Secondary**: #16213e (Dark Blue)
- **Accent**: #e94560 (Coral Red)
- **Background**: #0f0f1a (Dark Background)
- **Surface**: #1f1f3a (Card Background)
- **Text Primary**: #ffffff (White)
- **Text Secondary**: #a0a0b0 (Muted Gray)
- **Success**: #00d9a5 (Teal Green)

#### Typography
- **Font Family**: 'Outfit' for headings, 'DM Sans' for body
- **Logo**: 32px bold
- **Headings**: 24-48px
- **Body**: 16px
- **Small**: 14px

#### Spacing System
- Base unit: 8px
- Section padding: 80px vertical
- Card padding: 24px
- Grid gap: 24px

#### Visual Effects
- Card hover: translateY(-8px), box-shadow increase
- Button hover: brightness increase, scale(1.02)
- Smooth transitions: 0.3s ease
- Gradient accents on CTAs

### Components

#### Header
- Fixed position
- Blur background effect
- Logo on left, nav center, icons right
- Cart shows item count badge

#### Product Card
- Image with aspect ratio 1:1
- Product name, price, rating
- "Add to Cart" button
- Hover effect with shadow

#### Shopping Cart (Slide-out)
- Right-side drawer
- List of cart items with quantity controls
- Remove item button
- Subtotal display
- Checkout button

#### Hero Section
- Large promotional banner
- Gradient overlay
- Headline and subtext
- CTA button

## 3. Functionality Specification

### Core Features
1. **Product Display**
   - 8 sample products with images, names, prices, descriptions
   - Filter by category (All, Electronics, Fashion, Home)
   - Search functionality

2. **Shopping Cart**
   - Add products to cart
   - Update quantities
   - Remove items
   - Persistent cart (localStorage)
   - Cart item count in header

3. **Product Quick View**
   - Modal with product details
   - Add to cart from modal

4. **Navigation**
   - Smooth scroll to sections
   - Mobile hamburger menu

### User Interactions
- Click product card → Quick view modal
- Click "Add to Cart" → Item added, cart count updates
- Click cart icon → Cart drawer slides in
- Click outside cart → Cart closes
- Click category → Filter products

### Data Handling
- Products: Hardcoded JSON array
- Cart: localStorage persistence

## 4. Acceptance Criteria

### Visual Checkpoints
- [ ] Header is fixed with blur effect
- [ ] Hero section displays with gradient overlay
- [ ] Product grid shows 8 products
- [ ] Product cards have hover effects
- [ ] Cart drawer slides from right
- [ ] Mobile responsive at all breakpoints
- [ ] All colors match the palette

### Functional Checkpoints
- [ ] Products can be added to cart
- [ ] Cart count updates correctly
- [ ] Cart persists on page reload
- [ ] Quantity can be adjusted
- [ ] Items can be removed from cart
- [ ] Category filter works
- [ ] Search filters products

## 5. File Structure
```
iant/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
└── SPEC.md
