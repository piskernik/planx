# PlanX – Finanzplanung, lokal im Browser

PlanX ist eine Finanz- und Liquiditätsplanung für Gründerinnen und Gründer sowie kleine Unternehmen in Österreich. Die ganze App ist **eine einzige HTML-Datei**: ohne Server, ohne Konto, ohne Tracking. Alle Daten bleiben im Browser (localStorage) und werden nur gespeichert, wenn du sie selbst als Datei sicherst.

**Direkt starten:** https://piskernik.github.io/planx/

## Funktionen

- Planung über 4 Jahre, im ersten Jahr monatlich
- Umsatz (Produktion, Handel, Dienstleistung), Investitionen mit AfA, IFB und Gewinnfreibetrag, Personal, Aufwände, Finanzierung
- Einzelunternehmen (Einnahmen-/Ausgabenrechnung oder Bilanz), GmbH und FlexCo
- Einkommensteuer, Körperschaftsteuer und SVS-Beiträge (inkl. Jungunternehmer und Nachbemessung) werden automatisch gerechnet
- Kredite linear, als Annuität oder mit manueller Tilgung; tilgungsfreie Monate; Kreditrahmen
- Umsatzsteuer in der Liquidität, Kleinunternehmerregelung, Warenlager, Eröffnungsbilanz
- Liquiditätsplan, Bilanz, GuV, Kennzahlen (URG), Deckungsbeitrag und Break-even
- Prüfliste mit Ampel, Sensitivitätsanalyse mit Kipppunkt, bis zu drei Szenarien
- Bericht für Bank und Förderstellen (PDF/HTML), CSV-Export für Excel
- Import von Plan4You-Exporten (HTML oder kopierter Text)
- KI-Schnittstelle: Planung mit einem KI-Assistenten im lesbaren JSON-Format erstellen oder überarbeiten
- Automatische Versionen, Rückgängig/Wiederholen, Formeln (`=1800*12`) und Einfügen aus Excel
- Hell/Dunkel, offline nutzbar und installierbar (PWA)

## Nutzung

- **Online:** Seite öffnen und im Browser installieren (Chrome/Edge: Symbol in der Adressleiste; Safari: Teilen → „Zum Home-Bildschirm“ bzw. „Zum Dock hinzufügen“).
- **Lokal:** `PlanX.html` herunterladen und doppelklicken. Lokal funktioniert alles außer Installation und Offline-Modus.
- **Sichern:** In Chrome und Edge verknüpfst Du eine Planung einmal mit einer `.planx`-Datei (lesbares JSON) – danach wird jede Änderung automatisch dorthin gespeichert, z. B. in einen iCloud-, OneDrive- oder Nextcloud-Ordner. In Safari und auf iPhone/iPad: „Teilen“ (In Dateien sichern, AirDrop, Mail) oder Download. Daten nur im Browser können beim Löschen der Browserdaten verloren gehen.

## Selbst hosten

Den ganzen Ordner auf einen beliebigen Webserver mit https legen (z. B. GitHub Pages: Settings → Pages → Branch `main`, Ordner `/ (root)`). Es gibt keinen Build-Schritt und keine Abhängigkeiten.

| Datei | Zweck |
|---|---|
| `PlanX.html` | die komplette App |
| `index.html` | Weiterleitung auf `PlanX.html` |
| `manifest.webmanifest`, `sw.js`, `icon*` | PWA (Installation, offline) |

## Hinweise

Wie PlanX rechnet und was bewusst vereinfacht ist, steht in der App unter **Annahmen und Vereinfachungen** (Link in der Fußzeile bzw. `PlanX.html#annahmen`) und als Anhang im Bericht.


PlanX ist eine Planrechnung **ohne Gewähr**. Die Berechnungen (insbesondere Steuern und Sozialversicherung) sind vereinfacht und ersetzen keine Steuer- oder Rechtsberatung. Prüfe die Ergebnisse vor Bank- oder Förderanträgen mit deiner Steuerberatung.

PlanX ist kein Produkt der Wirtschaftskammer Österreich (WKO) oder der Austria Wirtschaftsservice (aws) und steht in keiner Verbindung zu Plan4You.

## Lizenz

[MIT](LICENSE) © 2026 Edgar Piskernik
