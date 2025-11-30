MurtalTaxi – Website (HTML Version)

Dies ist der vollständige HTML-Prototyp für die neue Website von MurtalTaxi, dem größten Taxi-Dienst im Murtal (Zeltweg · Judenburg · Knittelfeld · Spielberg).
Der Fokus liegt auf modernem UI/UX, mobiloptimiertem Design, hoher Lesbarkeit, klaren Call-to-Actions und Conversion-Optimierung.

Die Seite ist als statisches HTML-Projekt aufgebaut und kann später einfach zu WordPress, einem CMS oder einer mobilen Web-App erweitert werden.

🚀 Features
✔ Modernes Design

Dunkles, elegantes Farbthema

Großzügige Typografie

Radiale Lichteffekte und Tiefen-Shadows für Premium-Look

Weiche Animationen mit Fokus auf Klarheit und Bedienbarkeit

✔ Mobile First

Vollständig responsive

Mobile Navigation mit Burger-Menü

Mobil-optimierte Call-to-Action Buttons

✔ Taxi-spezifische Struktur

Hero-Bereich mit Sofort-Anruf-Button

Leistungen (Taxi, Airport, Krankenfahrten, Events)

Warum wir / USP

Über uns mit Firmenfakten

Kundenstimmen

Kontakt & Vorbestellungs-Formular

✔ Klarer Fokus auf Conversion

Telefonbutton ist immer sichtbar

Sticky Header

Kurze Wege zur Fahrt-Bestellung

Vertrauens-Elemente (Badge, Erfahrung, große Flotte)

📁 Projektstruktur
/
├── index.html # Hauptseite der Website
├── assets/
│ ├── img/ # Bilder / Flotte / Icons (optional)
│ ├── css/ # Separate Styles (optional)
│ └── js/ # Später: Map, Form-Handler, Analytics
└── README.md

In dieser Version ist das CSS inline im <style>-Block integriert, um einen schnellen Prototypen zu ermöglichen.

🛠 Technologien

HTML5

CSS3 (moderne Grid- und Flex-Layouts)

Vanilla JavaScript (nur für kleine Funktionen wie Jahreszahl)

Keine externen Libraries (kein Bootstrap, kein jQuery)

🔧 Installation & Nutzung

1. Lokal öffnen

Einfach index.html im Browser öffnen.

2. Auf Hosting hochladen

Beliebiger Webspace → Datei hochladen → fertig.
Funktioniert ohne Backend.

3. Optional: WordPress-Theme daraus bauen

Strukturierungsvorschlag:

header.php → Header + Navigation
footer.php → Footer
front-page.php → Hauptinhalt
functions.php → Theme-Support + Scripts
assets/ → Styles, Bilder, JS

🗺 Integration von Fahrer-Tracking (optional)

Das Projekt ist kompatibel mit deinem bestehenden System drivers-map.
Man kann später integrieren:

Live-Karte der Fahrer

Anzeige der verfügbaren Taxis

Anzeige von Wartezeiten

API-Anbindung (Vercel/Upstash)

Dies würde die Website deutlich attraktiver machen und echten Mehrwert für Kunden bieten.

🧭 Inhaltliche Struktur
Startseite enthält:

Hero – Taxi bestellen

Leistungen

Warum wir

Über uns

Kundenstimmen

Kontakt + Anfrageformular

Diese Struktur basiert auf einem vollständigen UI/UX-Audit österreichischer Taxi-Websites.

📈 Vorteile für das Unternehmen

Höhere Sichtbarkeit

Mehr direkte Anrufe

Stärkere Markenwirkung

Bessere Positionierung gegenüber lokalen Konkurrenten

Professioneller Auftritt für Firmenkunden

🔮 Roadmap / Weiterentwicklung
Phase 1 — Deployment der HTML-Version

Domain aufsetzen

Hosting einrichten

Formular per Mailjet / SMTP aktivieren

Analytics & Call-Tracking einbauen

Phase 2 — Funktionale Erweiterungen

Online-Preisrechner

Preiskalkulator für Flughafentransfers

Fahrer-Tracking (drivers-map)

Nachtzuschläge & Fixpreise

Phase 3 — WordPress / CMS Migration

ACF-Felder für dynamische Inhalte

SEO-Plugins

Mehrsprachigkeit (DE/EN/RU)

Phase 4 — Mobile App (als Wrapper)

Capacitor-App

Hintergrund-GPS

Push-Benachrichtigungen

👤 Autor

Aleksandr Mineev
Webentwickler · UI/UX · WordPress · Apps
Murtal, Österreich

📄 Lizenz

Dieses Projekt ist frei nutzbar für MurtalTaxi und dient als Grundlage für den Launch der neuen Website.
# MTSite
