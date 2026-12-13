# sipcode.co

Sip Code's landing page. A plain static site on GitHub Pages, set up the same way as nowherestudio.co.

## What's here

- `index.html`: the whole page (styles and the signup script live inside it)
- `site-config.js`: the settings you'll change most (form key, social links, analytics IDs)
- `logo.svg`: the walking cup-head figure
- `favicon.*`, `apple-touch-icon.png`, `share.png`: browser icons and the link preview image
- `fonts/`: Fraunces and Jost, self-hosted
- `CNAME`, `robots.txt`, `sitemap.xml`, `llms.txt`: domain and search setup

## Email signups

The form posts to Web3Forms. Each signup lands in the inbox tied to `FORM_ACCESS_KEY` in `site-config.js`, with the subject "New Sip Code signup".

## Going live

1. Settings > Pages: deploy from the `main` branch, root folder.
2. Custom domain: `sipcode.co` (the `CNAME` file sets this).
3. At your domain registrar, point `sipcode.co` at GitHub Pages: A records to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153, and a CNAME for `www` to `<your-github-user>.github.io`.
4. Once the domain checks out, turn on Enforce HTTPS.
