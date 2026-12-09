# Rook rond je huis

**Waar gaat de rook van je haardkachel heen?**

Een interactieve webpagina die laat zien hoe rook uit je schoorsteen zich rond je huis verspreidt. Je ziet een doorsnede van straat tot tuin, met een live stromingssimulatie: kies de windrichting en kijk of de rook bij je ramen, je dakterras of de aanzuig van je ventilatie terechtkomt.

🔗 **Bekijk de site:** https://cvanderstoep.github.io/haardkachel/

## Wat kun je ermee?

- **Live simulatie** van wind en rook in een doorsnede van het huis, met luchtsporen die de stroming zichtbaar maken.
- **Bovenaanzicht** met kompas om de windrichting te kiezen.
- **Meters** die per plek tonen hoeveel rook er komt (aanzuig ventilatie, ramen, terras): van blauw (schoon) via geel naar rood (veel rook).
- **Actuele gegevens**:
  - wind uit Rotterdam via [Buienradar](https://www.buienradar.nl);
  - de [Stookwijzer](https://www.stookwijzer.nu) van het RIVM voor de wijk.
- **Situaties** zoals een windstille winteravond met inversie.
- **Instellingen** voor het huis (dakrand, dakterras), de pijp (plek en hoogte), de stookbron (cv-ketel, haardkachel, smeulend vuur, open haard), de ventilatie-aanzuig en de omgeving (huis tegenover, boom).
- **Uitleg** over wat er gebeurt bij elke windrichting, en een uitklapbaar deel met de wiskunde achter de simulatie.

## Hoe werkt de simulatie?

De simulatie benadert de Navier-Stokes-vergelijkingen voor een onsamendrukbare luchtstroming, met een opwaartse kracht voor warme lucht (Boussinesq-benadering). Rook en temperatuur worden met de wind meegevoerd. Het raster heeft vakjes van 0,2 m en een tijdstap van ongeveer 0,01 s. Alles rekent live in je browser.

Het is een vereenvoudigd 2D-model: goed om te begrijpen *waarom* rook ergens terechtkomt, geen exacte voorspelling.

## Opbouw

De hele site is één bestand:

| Bestand | Inhoud |
|---|---|
| `index.html` | De pagina, met de opmaak (CSS) en de simulatie (JavaScript) erin |
| `README.md` | Deze uitleg |

Er is geen installatie of build-stap nodig. Lettertypen (Barlow en Barlow Condensed) komen van Google Fonts.

## Lokaal bekijken

Open `index.html` gewoon in je browser. Voor de actuele wind en Stookwijzer is een internetverbinding nodig.

## Bijwerken

De site wordt gepubliceerd met **GitHub Pages** vanaf de tak `main`. Na een wijziging:

```bash
git commit -am "Beschrijving van de wijziging"
git push
```

Binnen een paar minuten staat de nieuwe versie online.

## Bronnen

- Weergegevens: [Buienradar.nl](https://www.buienradar.nl)
- Stookwijzer: [RIVM / Stookwijzer.nu](https://www.stookwijzer.nu)
