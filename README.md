# Bureau Gerritsma — statische site

Platte HTML-pagina's, geen build-stap, geen CMS. Gehost op GitHub Pages vanuit deze repo.

## Pagina's
Zeven pagina's in het menu en in `sitemap.xml`:
- `index.html` (`/`) — home: Vastgoed · Technologie · Governance
- `vastgoed.html` — vastgoed
- `technologie-ai.html` — technologie en AI (incl. Paraaf, de AI-native ontwikkelstraat)
- `governance.html` — governance en het PARAAF-kader
- `ventures.html` — ventures en innovatie (o.a. LegendMatch en Bureau Fundament; logo's in `assets/initiatieven/`)
- `over.html` — over Rogier
- `contact.html` — contact

Daarnaast:
- `privacybeleid.html` — privacyverklaring (footer), **conceptversie, nog te laten checken door een jurist**
- Doorstuurpagina's (meta refresh + canonical, niet in de sitemap): `diensten.html` → `/`, `initiatieven.html` → `ventures.html`, `ai-ontwikkelstraat.html` → `technologie-ai.html`, plus de oude WordPress-adressen (zie Vindbaarheid).

## Bestanden
- `assets/style.css` — alle styling
- `assets/rogier-foto.png` — portretfoto (origineel); de site gebruikt `rogier-foto-340/480/700.webp`. Nieuwe foto: maak die drie WebP-formaten opnieuw. `rogier-rond-240/480.webp` is de ronde variant.
- `assets/hero-gracht-900/1280/1774.webp` — headerfoto

## Live zetten (GitHub Pages)

Vanaf november 2026 draait de site op **GitHub Pages** (gratis, statisch). Plesk is niet meer nodig.
- GitHub: Settings → Pages → Source `main`, map `/ (root)`, custom domain `bureaugerritsma.nl`, **Enforce HTTPS** aan.
- `CNAME` (met `bureaugerritsma.nl`) en `.nojekyll` laten staan.
- Elke push naar `main` gaat vanzelf live.
- DNS: vier A-records naar GitHub Pages en `www` als CNAME naar `rogiergerritsma.github.io`. MX-, SPF- en DKIM-records voor iCloud-mail nooit weghalen.

**Cache:** bij een wijziging in `assets/style.css` het versienummer in de link verhogen (`style.css?v=JJJJMMDDx`) op alle pagina's, anders tonen browsers de oude opmaak.

## Bestanden (aanvulling)
- `assets/menu.js` — hamburgermenu op mobiel
- `assets/thema.js` — donker thema: volgt de systeeminstelling, themaknop legt keuze vast in localStorage (`bg_thema`); `assets/logo-op-donker.svg` is het logo voor donkere achtergrond
- `assets/cookies.js` — cookiebalk en Google Analytics na toestemming
- `assets/analytics.js` — laadt Google Analytics pas na toestemming (was inline script)
- `assets/fonts.css` + `assets/fonts/` — zelf gehoste lettertypen Inter en Source Serif 4 (geen Google Fonts meer)

## Security headers
GitHub Pages kan geen eigen headers sturen. Daarom staat de Content-Security-Policy als `<meta>`-tag in de `<head>` van **elke pagina** (zelfde tekst overal). Die staat alleen scripts, stijlen en fonts van de eigen site toe (plus Google Analytics na toestemming). Daarom:
- **geen inline `<script>`, geen `onclick=` en geen `style=`-attributen** in de HTML; zet JavaScript in `assets/*.js` en opmaak in `assets/style.css`;
- een nieuwe externe dienst (bijv. een formulierdienst of embed) moet eerst in de CSP-meta van alle pagina's worden toegevoegd;
- een nieuwe pagina krijgt dezelfde twee meta-tags (CSP en referrer) als de bestaande.

HSTS en bescherming tegen inbedden (clickjacking) kunnen op GitHub Pages niet; daarvoor is een proxy zoals Cloudflare nodig.

## Nog in te vullen
- Telefoonnummer, adres en KvK-nummer op de contactpagina (nu `[placeholders]`).
- Privacybeleid laten toetsen.
- Contactformulier: deze site is puur statisch, dus een echt formulier heeft een externe dienst nodig (bijv. Formspree of Getform) — nu staat er alleen een mailto-link.

## Vindbaarheid (SEO)
- `robots.txt` en `sitemap.xml` staan in de root. Nieuwe pagina: voeg hem toe aan `sitemap.xml` en geef hem een `<link rel="canonical">`, een meta description en de og-tags, net als de bestaande pagina's.
- Gestructureerde gegevens (JSON-LD: Bureau Gerritsma, Rogier, website) staan alleen in `index.html`. Een `application/ld+json`-blok is data en geen script; de CSP blokkeert het niet.
- `google0c303f700d1e8b78.html` is de Search Console-verificatie. **Niet verwijderen**, anders vervalt de verificatie.
- Oude WordPress-adressen (`/contact/`, `/over-ons/`, `/over-ons-2/`, `/missie/`, `/home/`, `/privacybeleid/`) sturen via een kleine doorstuurpagina (meta refresh + canonical) door naar de nieuwe pagina. GitHub Pages kent geen echte redirects.
- Interne links naar de homepage wijzen naar `/`, niet naar `index.html`, zodat Google geen dubbele homepage ziet.
