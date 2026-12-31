# Ceylon Gem Bureau — Website Project

## Run locally
This is a static website; no build step is required. Open `index.html` directly, or serve the folder with Python:

```sh
cd website
python3 -m http.server 8000
```
Then visit http://localhost:8000/. Deploy the contents of this folder to the hosting document root.

## Sections
Home (`index.html`), Categories, Catalogue, Product Detail, Silver Jewellery, Gem Tours, About, Contact & Private Viewing, Wishlist, Shopping Bag, Checkout and Order Confirmation.

## Notes
The uploaded Stitch pages and their original design/content were retained as the basis for each section. Original local image assets are in `assets/`; the original project files are preserved in `original_source.zip`. Cart and wishlist behavior is demo/localStorage only. Checkout does not process real payments; enquiry forms do not transmit data to a server. Review contact details, payment providers, and external image availability before production launch.
