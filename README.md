# Carib Yacht Sailing, web v4

Statický web (HTML, CSS, JS) bez build kroku.

## Struktura
- `index.html` úvod
- `destinace/` přehled a mapa plaveb, čtyři oblasti (`karibik/`, `stredomori/`, `severni-more/`, `vzdalena-more/`) a v nich jednotlivé destinace
- `plan-plaveb/`, `sluzby/`, `pro-firmy/`, `nas-pribeh/` (historie a kapitáni), `jak-to-funguje/` (otázky a slovník), `kontakt/` (poptávkový formulář), `dekujeme/`, `404.html`
- `assets/styles.css` a `assets/main.js` jsou sdílené pro všechny stránky
- přesměrování starých adres: vlastní složky s přesměrovací stránkou (např. `kapitani/`) a skript v `404.html` pro celé skupiny adres
- `.nojekyll`, `sitemap.xml`, `robots.txt`

## Lokální náhled
Odkazy vedou na složky, proto web otevírej přes lokální server, ne dvojklikem:
`npx serve .` nebo `python3 -m http.server`

## Nasazení
GitHub Pages: Settings → Pages → Source „Deploy from a branch“, větev `main`, složka `/ (root)`.
Vlastní doména caribyacht.cz: postup krok za krokem v `NAVOD-DOMENA.md`.
Formulář na /kontakt/ odesílá poptávky do Google Apps Scriptu (složka `google-apps-script/`).

## Nová destinace
Zkopírovat existující destinaci ve stejné oblasti (např. `destinace/stredomori/turecko/`), upravit texty a přidat kartu na stránku oblasti (např. `destinace/stredomori/index.html`), podle potřeby na úvod a do `sitemap.xml`.

## Fotky
Všechny fotky jsou uložené ve webu, žádné odkazy na fotobanky. Fotky z fotobanky jsou v `assets/img/foto/` ve třech velikostech (`<id>-800.webp`, `-1400`, `-2000`) a v `<img>` se `srcset` a `sizes`. Vlastní fotky klienta jsou v `assets/img/` v podsložkách podle použití. Každý `<img>` má `width` a `height`. Náhledy pro sdílení jsou v `assets/img/og/` jako JPG 1200 × 630.
