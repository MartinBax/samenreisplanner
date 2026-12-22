# Samenreisplanner

Een kleine reisplanner voor twee personen: de een reist met het ov, de ander met een elektrische auto. De planner zoekt uit hoe ze het vroegst samen op de eindbestemming zijn, en houdt rekening met file, laden en boodschappen.

De hele site is één bestand voor Cloudflare Workers: `openbaar-worker.js`. De vaste adressen in de code zijn voorbeelden. Eigen adressen vul je na het inloggen in; die staan alleen in je eigen Cloudflare-opslag.

## Installeren

1. Maak in Cloudflare een Worker en plak de inhoud van `openbaar-worker.js` erin.
2. Koppel een KV-opslag met de naam `OPSLAG`.
3. Voeg onder Settings, Variables and Secrets toe:
   - `WACHTWOORD_REIZIGER` en `WACHTWOORD_BESTUURDER` (geheim, verschillend, minstens 10 tekens)
   - `TOMTOM_KEY` (geheim)
   - `GOOGLE_KEY` (geheim, mag ontbreken)
   - `CONTACT` (e-mailadres of website, verplicht voor Transitous)
4. Voor meldingen: voeg onder Settings, Trigger Events een Cron Trigger toe met `* * * * *`.

Zet sleutels en wachtwoorden nooit in de code.

## Bronnen

- Openbaar vervoer: [Transitous](https://transitous.org/sources/) en [© OpenStreetMap](https://www.openstreetmap.org/copyright)
- Auto: Google Maps of © TomTom
- Laders en winkels: © TomTom, aangevuld met Google Maps
- Weer: [Open-Meteo](https://open-meteo.com/)

## Licentie

MIT. Vrij te gebruiken, zonder garantie.
