# Gadgettro image slots

Product and category image references are centralized in `media-config.js`. The storefront reads each slot by a stable key, so a future admin page and backend can update image URLs without changing the product or category markup.

The product and category image slots currently point to the supplied JPEGs in `assets/products/`. Leave a slot blank to use its built-in illustration.

## Image slots

| Slot | Key in `media-config.js` | Suggested file path |
| --- | --- | --- |
| Electronics category | `categories.electronics` | `assets/products/coffee-frother.jpeg` |
| Kitchen & Home category | `categories.kitchen-home` | `assets/products/prestige-mukti-multi-cooker.jpeg` |
| Daily Gadgets category | `categories.daily-gadgets` | `assets/products/kitchen-gloves.jpeg` |
| Coffee Frother | `products.coffee-frother` | `assets/products/coffee-frother.jpeg` |
| Prestige Mukti Multi-Cooker | `products.prestige-mukti` | `assets/products/prestige-mukti-multi-cooker.jpeg` |
| Kitchen Apron | `products.kitchen-apron` | `assets/products/kitchen-apron.jpeg` |
| Long-Handled Kitchen Gloves | `products.long-handled-gloves` | `assets/products/kitchen-gloves.jpeg` |

The supplied hero animation remains a video asset and is not part of these slots. The future admin/backend can manage these same keys and return hosted URLs to the storefront.
