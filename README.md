# Mai avem mult? – joc de mașină cu voce

Fișiere: `index.html` (tot jocul), `manifest.json` + `sw.js` + `icon.svg` (ca să fie PWA: se instalează pe telefon și merge offline).

## Pasul 1: pe site
Urci cele 4 fișiere pe orice hosting static cu HTTPS (gratuit: GitHub Pages, Netlify, Cloudflare Pages).
Pe Android, în Chrome: meniul ⋮ › „Adaugă pe ecranul de pornire”. După prima deschidere merge și fără internet.

## Pasul 2: aplicație Android
Varianta simplă – TWA (Trusted Web Activity): după ce site-ul e online, folosești PWABuilder.com → „Package for stores” → Android.
Primești un .aab gata de pus în Google Play (cont de dezvoltator: 25 USD o singură dată).

Varianta cu mai multe funcții – Capacitor:
```
npm init -y && npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Mai avem mult?" ro.poqita.maiavemmult --web-dir .
npx cap add android && npx cap open android   # se deschide în Android Studio
```
Cu Capacitor poți adăuga ulterior: recunoaștere vocală („punct pentru Ana”), butoanele de pe volan/căști Bluetooth ca „Următoarea”, ecran mereu aprins.

## Vocea
Folosește vocea de sistem a telefonului (Web Speech API, ro-RO). Dacă sună cu accent: Setări › Limbă › Text în vorbire › Google › instalează limba română.
