Loti Luxe Nails Studio Website

A luxury editorial single-page website designed for Loti Luxe Nails, a private nail artistry studio owned by Motswana entrepreneur Lotsebeng Boikanyo and based in Gaborone, Botswana. Built with a warm, modern aesthetic, it allows clients to browse curated treatments in Botswana Pula (BWP), filter the lookbook portfolio, and submit booking requests directly via WhatsApp.

Business Information

Business Name: Loti Luxe Nails

Owner: Lotsebeng Boikanyo

Location: Gaborone, Botswana

Contact / WhatsApp: +267 75782249

✨ Features

Editorial Luxury Design: Warm color palette (#FAF7F2 Ivory, #231F20 Espresso, #C8A97E Champagne Gold, #F2EBE3 Blush) paired with Cormorant Garamond and Plus Jakarta Sans typography.

Interactive Services Menu: Category-filtered treatment list (All, Manicures, Extensions & Gel, Nail Art, Pedicures & Care) with pricing in BWP (P) and estimated treatment durations.

Filterable Lookbook & Lightbox: Portfolio gallery with category filters (Minimalist, Chrome & French, Editorial Art), click-to-zoom lightbox modal, and a direct "Book This Look" button that pre-selects the matching service.

Interactive Booking Modal:

Service dropdown and optional add-on checkboxes (chrome, micro-French, soak-off removal, nail art).

Live price and duration calculator.

Instant booking confirmation summary with a one-click WhatsApp redirect containing the pre-filled appointment details.

Responsive Navigation: Sticky glassmorphic navbar with a mobile-friendly hamburger menu.

Zero Build Step: Runs directly in any modern browser from a single index.html file.

🛠️ Tech Stack

HTML5

Tailwind CSS (via CDN)

Vanilla JavaScript (DOM rendering, filtering, lightbox, live calculator, WhatsApp integration)

Lucide Icons (via CDN)

Google Fonts (Cormorant Garamond & Plus Jakarta Sans)

🚀 Getting Started

Save the website file as index.html in a folder on your computer.

Double-click index.html to open it in any web browser (Chrome, Safari, Edge, Firefox), or serve it locally with an extension like VS Code Live Server.

No npm install or build tools are required.

🎨 Customization Guide

All content and settings live inside index.html and can be updated directly:

1. Update Your WhatsApp Number

Search for 26771000000 in index.html and replace it with Lotsebeng's WhatsApp number (26775782249 — no + or spaces). This appears in two places:

The footer WhatsApp link.

The booking confirmation button (whatsapp-send-btn).

2. Edit Services & Pricing

Scroll to the <script> section at the bottom of index.html and update the SERVICES and ADDONS arrays:

const SERVICES = [
    { id: 'russian-mani', name: 'Russian Manicure (Gel Overlay)', category: 'Manicures', price: 250, duration: 60, desc: '...' },
    // Add or edit services here
];


3. Swap Lookbook Photos

Replace the image URLs inside the GALLERY array in the <script> section with your own photos (either hosted URLs or local files in an images/ folder, e.g., images/my-set.jpg).

4. Update Studio Hours, Location & Socials

Edit the Footer section (<footer>) in index.html to change your opening hours, Gaborone location pin note, and Instagram handle (@lotiluxenails).

🌐 Free Deployment Options

Because this is a static single-file site, you can host it for free in minutes:

Netlify Drop: Drag and drop your folder containing index.html onto app.netlify.com/drop.

GitHub Pages: Push index.html and README.md to a GitHub repository and enable Pages in Settings → Pages.

Vercel: Import your GitHub repository or deploy via the Vercel CLI.

📄 License

© 2026 Loti Luxe Nails. Owned by Lotsebeng Boikanyo. All rights reserved.
