# Mengaji Fashion

A responsive React + CSS fashion storefront prototype.

## Run locally
1. Install Node.js (LTS).
2. Open this folder in PyCharm (File → Open).
3. In the terminal run:
   ```bash
   npm install
   npm run dev
   ```
4. Open the local URL printed by Vite.

## Included
- Responsive desktop and mobile layouts
- Expanded 18-piece product collection, search, category filters, sorting
- More dresses including red occasion dresses, co-ords, shirts, kurtis, jumpsuits, bottoms and clean-finish jeans
- Product quick view with colour, size and quantity selection
- Wishlist and shopping bag with quantity updates/removal
- Promo code `MENGAJI10`
- Local demo login/sign-up
- Camera permission + live camera preview with a visual garment overlay
- Demo checkout options (UPI, card, cash on delivery selection)

## Important production notes
This is a working front-end demo, not a live commerce backend.
- Product photos are external fashion/editorial image URLs from Unsplash, not copied from Savana/Myntra/Amazon/Flipkart. Replace them with licensed product photography and verified product data before launch.
- Login is local browser state only. Add a backend and secure authentication (for example, Firebase Auth or your own API).
- Checkout does not collect or process money. To accept real payments in India, integrate a payment provider such as Razorpay or Cashfree on a secure backend, use their official checkout flow, verify payment signatures server-side, and never store card/UPI credentials yourself.
- Camera preview is not true virtual try-on. It displays a transparent visual overlay over the live camera. A realistic AI try-on needs a dedicated virtual try-on model/API and consent/privacy handling.
- Add backend inventory, order management, delivery rates, returns policy, customer support and privacy/terms pages before public launch.
