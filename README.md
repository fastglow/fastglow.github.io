# FastGlow Cosmetics website demo

Responsive pink, white and deep-rose storefront inspired by the supplied skincare reference.

## Features
Responsive navigation and mobile menu; hero, category filters, searchable product catalogue, brand story, editorial section and footer; shopping bag with quantity controls and subtotal; WhatsApp order enquiry builder; configurable hosted payment link; CSV or published Google Sheets product feed; SEO and social-sharing metadata.

## Store configuration
Edit config.js. Set whatsappNumber to the store number in international digits-only format, email to the confirmed customer-care email, paymentUrl to an optional hosted payment link, and googleSheetCsvUrl to the published product CSV URL. Do not put payment secrets or private API keys in frontend files.

## Product catalogue
The included products.csv is demonstration content only. Replace names, descriptions, images, ZAR prices and stock with verified FastGlow catalogue data. Required columns: id,name,category,price,description,image,stock,on_sale,sale_price.

The storefront is connected to FastGlow's published Google Sheets product feed. Edit the published `products` tab to update products, add rows to add products, and remove rows to remove products; changes are loaded on each page visit. Keep the exact columns in row 1 (`id,name,category,price,description,image,stock,on_sale,sale_price`), use unique IDs and public HTTPS image URLs, and do not publish customer information. To mark a product on sale, set `on_sale` to `true` (or `yes`) and set `sale_price` to a positive amount below `price`; set `on_sale` to `false` and `sale_price` to `0` when it is not on sale. The storefront shows an ON SALE badge, the reduced price, and the original price crossed out; bag totals and WhatsApp order enquiries use the reduced price. To connect a different sheet, publish its product tab as CSV and set the published CSV URL in `config.js`.

## WhatsApp and payments
Checkout opens a prefilled, clearly organized WhatsApp order request with customer details, numbered items, quantities, unit prices, line totals and subtotal. It asks the store to confirm availability, delivery cost and payment options; an order is not confirmed until the store replies. The WhatsApp number must be configured. Payment options remain unavailable until a hosted payment URL is supplied. Secure automated payment verification requires a backend and provider webhooks.

## Deployment
Static site. Relative paths work inside the marketplace GitHub Pages subfolder. Before accepting orders, replace demo product data and configure verified business contact and payment details.
