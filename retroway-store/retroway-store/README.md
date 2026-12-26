# RetroWay — multi-page e-commerce demo

A responsive static website prototype made from the brand assets supplied for this project. The visual direction follows the RetroWay wordmark: warm cream, caramel/orange and deep espresso, with animated ambient gradients, frosted-glass panels, hover motion and mobile navigation.

## Pages

- `index.html` — animated storefront homepage
- `shop.html` — product grid, category filters, search and sorting
- `collections.html` — curated collection landing page
- `product.html?id=levitation` — product details, image gallery, size selection, quantity, add-to-bag and order-now actions
- `cart.html` — persistent browser cart with quantity controls
- `checkout.html` — customer details and WhatsApp order-request handoff
- `about.html` — brand story
- `contact.html` — contact information and WhatsApp enquiry form
- `size-guide.html` — illustrative size chart
- `faq.html` — frequently asked questions

## Run locally

Open `index.html` in a browser, or serve the folder with any static web server. No npm install or build step is required.

## Deploy to Render (Static Site)

1. Push the **contents** of this folder to the root of a GitHub repository.
2. Create a new **Static Site** on Render and connect that repository.
3. Root Directory: leave blank when the site files are in the repository root.
4. Build Command: leave blank.
5. Publish Directory: `.`

If you keep this project inside a subfolder in the repository, set Root Directory to that folder name instead.

## Before using it for a real store

This is a frontend demo, not a production commerce backend. Cart items are stored in the visitor's browser. Checkout creates a WhatsApp message; it does not save orders to a database, send automated notifications, reserve stock or process payments.

Please confirm or replace all demo content before launch:

- Demo prices and sale prices in `assets/js/products.js`.
- Product names, specifications, sizes, measurements, availability and return/shipping policies.
- The sample size chart in `assets/js/app.js` (search for `sizeGuidePage`).
- Contact data and social URLs in `assets/js/app.js` (`waNumber`, footer and contact page). The phone and Instagram details were transcribed from the supplied social profile screenshot; confirm that they are current.
- `hello@retroway.example` is a placeholder email, not a real mailbox.
- The current catalogue includes three sweatshirt designs visible in the supplied collage. The RETRO KICKS area is labelled as coming soon because no shoe product photos or details were provided.

For a production launch, connect a backend/database, server-side order validation, inventory management, privacy/terms pages, analytics and the payment methods actually supported by the business.

## Attribution

The footer displays “Website crafted by Bijoy Mondal” as requested.
