# SecondFlower - Startup Demo Design Document

## 1. Overview
SecondFlower is a modern, eco-conscious marketplace for reselling flowers. It aims to reduce waste by giving bouquets and plants a "second life."

## 2. Design Language (Apple / Airbnb Inspired)
- **Palette**:
  - `bg-cream`: #FDFCF8
  - `primary-green`: #5F7161
  - `accent-warm`: #D4A373
  - `urgent-coral`: #E76F51
  - `text-dark`: #2D3142
- **Typography**: Inter (Sans-serif) - clean and high-readability.
- **Atmosphere**: Minimalist, high white-space, soft rounded corners (16px+), subtle shadows.
- **Animations**:
  - Fade-in on scroll.
  - Scale-up on card hover.
  - Smooth transitions between sections.

## 3. Pages & Features
### 1. Home (`index.html`)
- **Hero**: Immersive flower background, bold typography, glassmorphism search bar.
- **Sections**: "Why SecondFlower?", "Featured Blooms", "How it works".

### 2. Marketplace (`marketplace.html`)
- **Grid**: Responsive 3-4 column grid.
- **Cards**: High-quality imagery, location pin, price, and "Urgent" tag if applicable.
- **Filters**: Category (Bouquets, Dried, Plants), Price Range, Location.

### 3. Product Detail (`product.html`)
- **Layout**: Large image gallery on left/top, sticky info sidebar.
- **Actions**: "Contact Seller via Telegram" (CTA), "Share", "Favorite".

### 4. Add Listing (`add-listing.html`)
- **UI**: Multi-step or clean single-page form.
- **Features**: Drag & drop zone (visual), preview card.

### 5. About (`about.html`)
- **Content**: The mission to eliminate floral waste. High-impact photography.

## 4. Technical Implementation
- **Data**: Initial mock data stored in `js/data.js`.
- **State**: `localStorage` to persist user-added listings.
- **Logic**: Vanilla JS modules to handle routing params and dynamic rendering.
- **Responsiveness**: Mobile-first CSS with media queries for tablet/desktop.

## 5. Directory Structure
```
second-flower/
├── index.html
├── marketplace.html
├── product.html
├── add-listing.html
├── about.html
├── css/
│   ├── main.css
│   └── components.css
├── js/
│   ├── data.js
│   ├── app.js
│   ├── marketplace.js
│   └── product.js
└── assets/
    └── (Images via Unsplash placeholders)
```
