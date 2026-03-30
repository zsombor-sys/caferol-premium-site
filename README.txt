CAFEROL PREMIUM SITE

INDÍTÁS / START

1) Csomagold ki a zipet.
2) Nyisd meg a mappát VS Code-ban.
3) Terminálban futtasd:

Mac / Linux:
./start-local.sh

Windows:
start-local.bat

Ha ez valamiért nem menne, akkor kézzel:
python3 -m http.server 5500
vagy
py -m http.server 5500

Majd böngészőben:
http://localhost:5500

FÁJLOK
- index.html
- styles.css
- script.js
- assets/
- start-local.sh
- start-local.bat

MEGJEGYZÉS
- A weboldal sima HTML/CSS/JS, nem kell npm install.
- A Google Maps blokk internetkapcsolattal működik.
