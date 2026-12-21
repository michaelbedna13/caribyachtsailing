# Přepnutí domény caribyacht.cz na nový web

Nový web běží na GitHub Pages. Doména caribyacht.cz zatím ukazuje na starý WordPress (hosting na IP 91.239.200.55). Přepnutí zabere asi 15 minut práce a pak několik hodin čekání, než se změna DNS projeví.

## Než začnete

- **E-mail na doméně.** Starý web uvádí adresu info@caribyacht.cz. Pokud na doméně běží e-mail, **záznamy MX a ostatní záznamy pro poštu neměňte ani nemažte.** Měníte jen záznamy pro web (A, AAAA a www).
- **Hosting nerušte hned.** Pokud je e-mail u stejného hostingu jako starý web, zrušení hostingu by vypnulo i poštu. Hosting zrušte až po ověření, kde e-mail běží.
- **Staré adresy.** Nový web už přesměrovává všechny adresy ze starého WordPressu (246 adres), takže odkazy z Googlu a od lidí budou fungovat dál.

## 1. DNS u registrátora domény

V administraci domény (tam, kde doménu platíte) najděte nastavení DNS a upravte:

**Hlavní doména `caribyacht.cz`**, záznamy typu A (stávající A záznamy smažte a nahraďte těmito čtyřmi):

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

Pokud administrace umožňuje záznamy AAAA (IPv6), přidejte i tyto čtyři (stávající AAAA smažte):

```
2606:50c0:8000::153
2606:50c0:8001::153
2606:50c0:8002::153
2606:50c0:8003::153
```

**Subdoména `www`**, záznam typu CNAME (pokud tam je A záznam, smažte ho):

```
michaelbedna13.github.io
```

## 2. Nastavení na GitHubu

1. Otevřete repozitář `michaelbedna13/caribyachtsailing` → Settings → Pages.
2. Do pole **Custom domain** napište `caribyacht.cz` a uložte. GitHub sám přidá do webu soubor `CNAME`.
3. Počkejte, až kontrola DNS ukáže zelenou fajfku (může trvat i několik hodin).
4. Zaškrtněte **Enforce HTTPS**. Certifikát se vystaví automaticky, někdy to trvá do druhého dne.

Doporučené zabezpečení: v nastavení svého účtu na GitHubu (ikona profilu → Settings → Pages → Add a domain, ne v nastavení repozitáře) doménu ověřte přes TXT záznam. Nikdo jiný ji pak nemůže napojit na svůj web.

## 3. Kontrola

- `https://caribyacht.cz` a `https://www.caribyacht.cz` ukazují nový web, zámeček v prohlížeči svítí.
- Stará adresa, třeba `https://caribyacht.cz/kapitani/`, se přesměruje na Náš příběh.
- Pošlete si e-mail na adresu na doméně a ověřte, že pošta chodí.

## 4. Google

1. Otevřete [Google Search Console](https://search.google.com/search-console) a přidejte doménu `caribyacht.cz` (ověření přes TXT záznam v DNS).
2. V části Soubory Sitemap odešlete `https://caribyacht.cz/sitemap.xml`.
3. V části Kontrola URL nechte zaindexovat úvodní stránku.

Doporučujeme i [Firemní profil Google](https://www.google.com/business/) s adresou sídla a telefonem, aby se firma ukazovala v Mapách.

## Po přepnutí

V `CLAUDE.md` smažte větu, že soubor `CNAME` se zatím nepřidává.
