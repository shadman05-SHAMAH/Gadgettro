# Gadgettro image slots

Product and category image references are centralized in `media-config.js`. The storefront reads each slot by a stable key, so a future admin page and backend can update image URLs without changing the product or category markup.

Current image URLs are blank. The existing illustrations remain as fallbacks until real image URLs are supplied.

## Image slots

| Slot | Key in `media-config.js` | Suggested file path |
| --- | --- | --- |
| Electronics category | `categories.electronics` | `images/categories/electronics.webp` |
| Kitchen & Home category | `categories.kitchen-home` | `images/categories/kitchen-home.webp` |
| Daily Gadgets category | `categories.daily-gadgets` | `images/categories/daily-gadgets.webp` |
| Coffee Frother | `products.coffee-frother` | `images/products/coffee-frother.webp` |
| Prestige Mukti Multi-Cooker | `products.prestige-mukti` | `images/products/prestige-mukti.webp` |
| Kitchen Apron | `products.kitchen-apron` | `images/products/kitchen-apron.webp` |
| Long-Handled Kitchen Gloves | `products.long-handled-gloves` | `images/products/long-handled-gloves.webp` |

The supplied hero animation remains a video asset and is not part of these slots. The future admin/backend can manage these same keys and return hosted URLs to the storefront.
