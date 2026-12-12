# Frienza Fragrance — Dark Luxury Storefront

A responsive Next.js + TypeScript storefront using the Frienza product photographs supplied in the earlier conversation. The approved visual direction is Dark Luxury: near-black backgrounds, champagne-gold accents, editorial serif headlines, restrained transitions and cinematic image treatments.

## Store information configured

- WhatsApp orders: `03370611399` (`923370611399` in international format).
- Payment: Cash on Delivery.
- Delivery: Free, Lahore only.
- Estimated delivery: 3–4 working days.
- Returns: request within 3 days of receiving the order.
- Return shipping: customer pays 30% of the product price.
- Exchanges: not available.
- Product availability: shown as In Stock; no exact quantities are displayed publicly.

## Products

| Product | Size | Price |
|---|---:|---:|
| Venta | 50 ml | Rs. 2,500 |
| Majesty Black | 50 ml | Rs. 2,500 |
| Sarhos | 50 ml | Rs. 2,500 |
| Elora | 30 ml | Rs. 1,500 |
| Avira | 30 ml | Rs. 1,500 |
| Gizli | 30 ml | Rs. 1,500 |

Product names, sizes, prices and image assignments are in `src/lib/products.ts`.

## Original product photography

The supplied Frienza photographs are retained in `public/products/`. Three individual collection images for Elora, Avira and Gizli are crops from the supplied multi-product campaign artwork. These are crops, not newly photographed products. **Please verify the bottle-size artwork before launch:** the supplied campaign collage visibly prints `50 ml` on the Elora, Avira and Gizli bottles, while the product information supplied for this storefront says `30 ml`. The crops hide the printed volume line in the collection tiles, but the original artwork itself should be corrected by the brand before using it in any new marketing material.

## Ordering and data storage

- The cart is stored in the visitor's browser (`localStorage`).
- Once the Apps Script deployment URL and private secret are configured, checkout saves each order to the connected Google Sheet first, then opens WhatsApp so the customer can send the order and receive confirmation.
- Until those two environment variables are configured, order saving is deliberately disabled and checkout displays a setup message rather than pretending an order was saved.
- `/admin` remains a local availability preview. It is not a secure multi-user admin panel and does not update shared inventory in Google Sheets.

## Run locally

Requirements: Node.js 20.9+ and npm.

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

Production build:

```bash
npm run build
npm run start
```

## Deploy to Vercel

1. Push this project to a GitHub repository.
2. Import the repository in Vercel.
3. Keep the framework as Next.js and the default build settings.
4. Deploy. Vercel will provide a `*.vercel.app` domain.

## Main files

- `src/app/page.tsx` — homepage
- `src/app/globals.css` — Dark Luxury theme
- `src/lib/products.ts` — product catalogue
- `src/lib/whatsapp.ts` — WhatsApp destination
- `src/app/checkout/page.tsx` — cart and WhatsApp checkout
- `src/app/contact/page.tsx` — contact, delivery and returns policies

## Google Sheets order database setup

The website now includes a server-side Google Sheets order receiver. Orders are written to the `Orders` tab before the customer is redirected to WhatsApp. Product prices are recalculated on the server from `src/lib/products.ts`.

1. Open the supplied spreadsheet: `https://docs.google.com/spreadsheets/d/1g9OBIk5ibkN8uYSdxKgItZ8PjX0f1UwhWHdvQXuXlBU/edit`.
2. Open **Extensions → Apps Script**.
3. Replace the editor contents with `google-apps-script/Code.gs` from this project.
4. Replace `REPLACE_WITH_A_NEW_LONG_RANDOM_SECRET` with a new private random value. Do not reuse a secret previously pasted into a chat or public file.
5. Save, choose `setupFrienzaSheets` in the function dropdown, and click **Run**. Approve the Google permissions. This creates `Orders` and `Products` tabs if they do not already exist, and seeds the product list only when the Products tab is empty.
6. Click **Deploy → New deployment → Web app**. Set **Execute as: Me** and access to **Anyone** (or the broadest option available that allows anonymous website orders). Deploy and copy the URL ending in `/exec`.
7. Create `.env.local` in the project root by copying `.env.example`. Set:

   ```env
   SHEET_URL=https://script.google.com/macros/s/PASTE_DEPLOYMENT_ID/exec
   SHEET_SECRET=PASTE_THE_SAME_PRIVATE_SECRET
   ```

8. Restart the local server after editing `.env.local`. For Vercel, add both values under **Project → Settings → Environment Variables**, then redeploy.
9. Test a small order and confirm that it appears in the `Orders` tab. The website only continues to WhatsApp after the sheet confirms the save.

Keep `SHEET_SECRET` in server environment variables only. Never add it to a `NEXT_PUBLIC_` variable or browser-side code. If the Apps Script code changes later, deploy a new version from **Deploy → Manage deployments → Edit → New version**.

The spreadsheet link alone does not authorize the website to write to the sheet. The Apps Script web-app deployment URL and matching private secret are required before live order storage works.
