# Faima Organic & Herbal Research Center — Website

A static e-commerce website for Faima Organic & Herbal Research Center, a Kampala, Uganda-based business selling organic and herbal wellness products.

## Live site
https://faimaorganics.online (pending deployment)

## Tech stack
- HTML5 / CSS3 (no framework, hand-built)
- Vanilla JavaScript for checkout button wiring
- Flutterwave Payment Links for checkout (cards + mobile money)
- Hosted on GitHub Pages
- Custom domain via [registrar name]

## Project status
This project is being built incrementally as both a live business site and a hands-on DevOps/DevSecOps learning project.

- [x] Site scaffold, branding, and layout
- [x] Product catalog (4 products)
- [x] Legal disclaimer (FDA/DSHEA compliant language)
- [x] Draft shipping & returns policy
- [ ] Real product descriptions and photos
- [ ] Flutterwave payment links wired in
- [ ] GitHub Pages deployment
- [ ] Custom domain (faimaorganics.online) connected via DNS
- [ ] CI/CD pipeline via GitHub Actions (auto-deploy on push to main)
- [ ] Automated checks in pipeline (HTML validation, link checking, Lighthouse audit)
- [ ] Stretch goal: migrate hosting to AWS (S3 + CloudFront + Route53) via Terraform

## Local development
This is a static site — no build step required. Open `index.html` directly in a browser to preview.

## Structure
```
.
├── index.html      # Full site: markup, styles, and checkout script
└── README.md
```

## Payment setup
Checkout buttons are wired to Flutterwave Payment Links. To connect real payments:
1. Create a Flutterwave account and generate a Payment Link per product
2. Open `index.html`, find the `paymentLinks` object near the bottom
3. Paste each product's link into its matching key

## Disclaimer
This site includes required FDA/DSHEA disclaimer language for herbal/dietary supplement marketing in the US. Verify current requirements before scaling this business, as regulations may change.

## Author
Hawa Nakandi