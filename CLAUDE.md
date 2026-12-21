# Carib Yacht Sailing, web

Statický vícestránkový web (HTML, CSS, JS) bez build kroku. Hostováno na GitHub Pages z tohoto repozitáře. Vlastní doména caribyacht.cz se napojí později (soubor `CNAME` zatím nepřidávat).

## Pravidla pro texty
- Nikdy nepoužívat dlouhou pomlčku (em dash). Místo ní čárka, dvojtečka nebo nová věta.
- Čeština, vykání, klidný prémiový tón. Žádné superlativy ani marketingové fráze.
- Nevymýšlet fakta o firmě, kapitánech, cenách ani termínech. Co není ověřené, označit v kódu komentářem OVĚŘIT.

## Design
- Styl webu popsaný v této sekci má přednost před doporučeními skillů (např. frontend-design, impeccable, ui-ux-pro-max, web-design-guidelines). Když skill radí něco, co je s tímto stylem v rozporu (jiná písma, nové barvy, přechody, stíny, ikonky, výraznější efekty), řídit se tímto souborem. Ze skillů přebírat jen to, co styl nemění: přístupnost, výkon, opravy chyb.
- Nadpisy, čísla, citace a logo: Nohemi (WOFF2 od autora v `assets/fonts/`, řezy 300–800; freeware, soubory neupravovat, licence v `LICENSE-Nohemi.txt`). Váhy: hlavní nadpisy, názvy destinací a velká čísla 700, ostatní nadpisy 600, velké citace a úvodní věty 300. Logo: „CARIB YACHT“ v Nohemi 700 verzálkami, pod tím menší „SAILING“ v brass-light; plachta o polovinu vyšší než text (50 px, na mobilu 44 px). Text: Hanken Grotesk (400, 500, 600) z Google Fonts.
- Běžný text odstavců tmavý (`--ink`), šedá (`--stone`) jen pro drobné popisky a doplňky.
- Drobné texty jen tam, kde přidávají informaci: žádné podnadpisy, které jen opakují nadpis, žádné nadpisky nad kartami.
- Verzálky s prokladem jen u menu, navigace v rámci stránky, tlačítek a loga. Popisky, role, nadpisky a štítky psát běžně (první velké písmeno), bez prokladu.
- Barvy jsou jako proměnné v `assets/styles.css` (:root): midnight, ivory, brass. Akcent „brass“ je tlumený písek (#9E8C6C, světlý #CFC2A6, na text #6B5D45), ne zlatá. Nové barvy nepřidávat.
- Prémiový, vzdušný styl: velké fotky, tenké linky, hodně prostoru. Žádné kartičky se stíny, ikonky v kolečkách, barevné přechody ani štítky typu „Nejčastější volba“. Výzvy k akci vždy jako tlačítka (.btn nebo .line-link).
- Výjimka: reference hostů na úvodu a v Kontaktu (`.quotes.featured`) jsou karty s jemným stínem a vodoznakem plachetnice z loga (na ivory pozadí bílé, na bílém v ivory). Na mobilu jsou reference vodorovný pás se stejně velkými kartami. Stejně tak karty kapitánů na stránce Náš příběh (`.crew`) a jejich rozbalený profil (`.cap-detail`). Na přání klienta, jinde stíny nepoužívat. Plán plaveb na úvodu (`.pcards`) jsou karty s fotkou přes celou plochu a textem dole na ztmavení (jen kvůli čitelnosti), bez stínu, na tmavé sekci. Stejné karty na výšku, čtyři v řadě (osm plaveb ve dvou řadách), pod 1100 px vodorovný pás. Celá karta je odkaz, dole termín a malé vyplněné tlačítko „Detail plavby“ (vidět i bez najetí myší).
- Všechny stránky musí fungovat na mobilu i desktopu.
- Hero sekce mají tři typy, jiné nevymýšlet:
  1. Úvod: fotka přes celou obrazovku (`.hero.home`).
  2. Zážitkové stránky (destinace, oblasti, detaily destinací, Plán plaveb, Pro firmy, Náš příběh): fotka (`.hero.page`), nadpis, jedna věta podtitulku a nejvýš jedno tlačítko. Nadpisek jen u detailu destinace, a to jako odkaz zpět na oblast.
  3. Informační stránky (Služby, Jak to funguje, Kontakt, Děkujeme, 404): textová hlavička bez fotky (`.page-head`), nadpis, podtitulek, případně řada odkazů na části stránky. Bez nadpisku (výjimka 404).
- Námořní mapa jako pozadí (`.map-bg`, `assets/img/mapa-svetla.svg`, v patičce `mapa-tmava.svg`) používat střídmě: jen Kontakt, úvod Pro firmy a patička. Nepřidávat ji za dlouhé texty.
- Výjimka: stránka Destinace má „Mapu plaveb“ (`.vmap`, pevnina `assets/img/svet.svg`). Je to obsah, ne pozadí: mapa zůstává na místě a při posouvání se přibližuje k oblastem. Při přidání destinace doplnit i její bod a odkaz do mapy.

## Struktura
- Fotky jsou uložené přímo ve webu, žádné odkazy na fotobanky (Unsplash apod.). Fotky z fotobanky jsou v `assets/img/foto/` jako `<id>-800.webp`, `<id>-1400.webp` a u velkých fotek `<id>-2000.webp`, u fotek v hero sekci navíc `-2800` a `-3600` (kvůli ostrosti na Retina displejích), v `<img>` se `srcset` a `sizes`. Hero sekce je nízká a široká (na desktopu kolem 2,8 : 1), proto do ní vybírat fotky, kde se hlavní motiv vejde do vodorovného pásu, a výřez kontrolovat na šířce 1920 px. Vlastní fotky klienta v `assets/img/` (podsložky podle použití).
- Sdílené styly a skript: `assets/styles.css`, `assets/main.js`. Hlavička a patička jsou na každé stránce stejné, při změně upravit všude. V hlavičce má „Destinace“ rozbalovací nabídku čtyř oblastí (`.nav-dd`), v mobilním menu je pod ní sbalená podnabídka (`.menu-sub`), rozbalí se šipkou (`.menu-dd`).
- Odkazy jsou relativní a vedou na složky (`kapitani/`), ne na `index.html`.
- Úvod, pořadí sekcí: hero, o firmě (ivory), plán plaveb (tmavá), destinace (bílá), kapitáni jako řada portrétů `.crew-strip` (ivory, karta vede na profil na Náš příběh), reference (bílá), firemní plavby (tmavá), služby jako seznam s tenkými linkami `.svc-grid` (bílá), závěrečný banner.
- Plán plaveb: stránka `plan-plaveb/` (adresa bez roku, každý rok se jen přepíše) a karty na úvodu (`#plan-plaveb`), které na ni vedou.
- Nová destinace: zkopírovat existující destinaci ve stejné oblasti (např. `destinace/stredomori/turecko/`), pak přidat kartu na stránku oblasti (např. `destinace/stredomori/index.html`), podle potřeby na úvod a do `sitemap.xml`.
- Staré adresy z původního webu: GitHub Pages neumí přesměrování 301. Jednotlivá stará adresa dostane vlastní složku s přesměrovací stránkou (vzor např. `kapitani/index.html`: canonical, meta refresh a `location.replace`). Celé skupiny adres (např. `/kategorie/*`) se přesměrují skriptem v `404.html`.
- `.nojekyll` v kořeni nechat, jinak GitHub Pages web prožene Jekyllem.

## SEO
- Každá stránka má vlastní title, description, canonical a Open Graph.
- Strukturovaná data (JSON-LD) udržovat v souladu s obsahem.
