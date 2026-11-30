# Abdul Rauf Gift Center — Website

E-commerce website for **Abdul Rauf Gift Center**, located in Haji Shamby Market, Turbat, Kech, Balochistan, Pakistan.

## Website Features

- **Online Storefront:** Browse products and shop categories from the main website.
- **Product Details:** View product information and photos.
- **Search & Categories:** Find products using the available store navigation and category filters.
- **Shopping Cart:** Add products to the cart and review an order before checkout.
- **Checkout & Payments:** Supports the store's listed payment options:
  - Cash on Delivery
  - Cash at Shop
  - Easypaisa
  - JazzCash
  - Bank Transfer
- **WhatsApp Orders:** Continue an order through the store's WhatsApp contact.
- **Product Sharing:** Share product links from the website.
- **Admin Panel:** Open the admin panel from the website's **More** menu.
- **Product Management:** Admin tools for managing store products, including adding, editing, and deleting products.
- **Supabase Integration:** Uses Supabase for the website's connected data and authentication.
- **Responsive Layout:** Designed for use on mobile phones and desktop browsers.

## Website Pages and Files

- `index.html` — Main customer-facing website.
- `admin.html` — Admin panel.
- `netlify/functions/product-share.mjs` — Netlify serverless function used for product share previews.
- `netlify.toml` — Netlify publishing and Functions configuration.
- `favicon.png` — Website icon.
- `sitemap.xml` — Sitemap for search engines.

## Technology

- HTML, CSS, and JavaScript
- Supabase
- Netlify Hosting
- Netlify Functions (Node.js)

## Deployment on Netlify

1. Push the project files to a GitHub repository.
2. In Netlify, choose **Add new site** → **Import an existing project**.
3. Connect the GitHub repository.
4. Set the publish directory to `.` (the project root).
5. Deploy the site.
6. If required by your deployment setup, configure the Supabase environment variables in Netlify.

The repository includes a `netlify.toml` file with the publish directory and Functions directory configuration.

## Supabase Configuration

The website connects to Supabase. Configure the correct project URL and public publishable/anonymous key wherever the website code expects them.

**Security notes:**
- Never put a Supabase `service_role` key or any private secret in browser-side HTML or JavaScript.
- Use Supabase Row Level Security (RLS) policies to control access to database records.
- Restrict admin access through the authentication and authorization checks in the project.
- Keep private credentials in Netlify environment variables when they are used by server-side Functions.

## Local Testing

Because this project uses a Netlify Function for product share previews, test the full site with Netlify's local development tooling rather than opening the HTML file directly.

## Store Information

- **Business:** Abdul Rauf Gift Center
- **Location:** Haji Shamby Market, Turbat, Kech, Balochistan, Pakistan
- **TikTok:** [@jaleelrauf9t9](https://www.tiktok.com/@jaleelrauf9t9)

## Notes

- Keep `index.html`, `admin.html`, `netlify/`, and `netlify.toml` in the expected project structure when uploading the repository.
- After pushing changes to the connected GitHub branch, Netlify can publish the updated website automatically if continuous deployment is enabled.
