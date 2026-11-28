# Angela — Personal Profile Website

A responsive personal profile website built with plain HTML, CSS, and JavaScript. It is ready for GitHub Pages and a custom Porkbun domain.

## Files
- `index.html` — page content and sections
- `style.css` — responsive corporate styling
- `script.js` — mobile navigation and current footer year

## Before publishing
1. Replace the sample name and bio if needed.
2. Replace `hello@builtbyangela.dev` with your real contact email.
3. Replace the LinkedIn placeholder (`href="#"`) with your profile URL or remove it.
4. Update the project descriptions and add links/screenshots for real projects.

## Publish with GitHub Pages
1. Upload all three website files to the root of your GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`, then Save.
5. Under **Custom domain**, enter `builtbyangela.dev` and Save.

## Porkbun DNS for GitHub Pages
At Porkbun, use these records for the apex/root domain:

| Type | Host | Answer |
|---|---|---|
| A | (blank) | 185.199.108.153 |
| A | (blank) | 185.199.109.153 |
| A | (blank) | 185.199.110.153 |
| A | (blank) | 185.199.111.153 |

Add this record for `www`:

| Type | Host | Answer |
|---|---|---|
| CNAME | www | NiksKiks43.github.io |

Remove conflicting old root A/ALIAS records and any conflicting `www` record. Keep any email-related MX/TXT records if you use domain email. DNS can take time to propagate.

Once GitHub issues the certificate, return to **Settings → Pages** and enable **Enforce HTTPS**.
