# Strausberg Demo-Websites (AR Swift)

Statische Demo/Vorschau-Websites für lokale Betriebe in Strausberg (Betriebe ohne eigene Website).
Jede Seite ist voll funktionsfähig: echter Name, Telefon (Call-Button) und E-Mail (Mail-Button) des Betriebs.
Alle Seiten sind auf **noindex** gesetzt (Vorschau, kein öffentlicher Launch).

## Struktur
```
/index.html                 -> Übersicht (verlinkt alle Demos)
/awe-ehrentraut/index.html  -> ein Betrieb = ein Ordner = eine URL
/ee-carservice/index.html
... (10 Betriebe insgesamt)
```
Jeder Ordnername wird zur URL: z. B. `deine-domain.vercel.app/awe-ehrentraut`

## Deploy: GitHub -> Vercel (empfohlen)
1. Neues GitHub-Repo anlegen, z. B. `strausberg-demos` (unter github.com/m-adnan1122).
2. Diesen Ordner pushen:
   ```bash
   cd strausberg-demos
   git init
   git add .
   git commit -m "Strausberg demo sites"
   git branch -M main
   git remote add origin https://github.com/m-adnan1122/strausberg-demos.git
   git push -u origin main
   ```
3. Auf vercel.com -> "Add New Project" -> das Repo importieren.
   Framework Preset: **Other** (reine HTML-Seiten, kein Build nötig). Deploy.
4. Fertig: jede Seite liegt unter `projekt.vercel.app/<ordner>`.
   Beispiel-Link für einen Betrieb: `projekt.vercel.app/awe-ehrentraut`

### Pro Betrieb eine eigene Subdomain (optional, stärkerer "das ist IHRE Seite"-Effekt)
- Entweder je Betrieb ein eigenes Vercel-Projekt (Projektname = Subdomain), oder
- später eine echte Domain registrieren (z. B. `awe-ehrentraut.de`) und in Vercel verbinden.

## Daten eines Betriebs ändern
In `<betrieb>/index.html` ganz unten im `<script>` steht:
```js
const BUSINESSES = [ {"name":"...", "phone":"...", "email":"...", "address":"..."} ];
```
Name / Telefon / E-Mail / Adresse hier anpassen, committen, pushen -> Vercel deployed automatisch.

## Neue Betriebe hinzufügen
Einen bestehenden Ordner kopieren, umbenennen, die 4 Werte oben anpassen, in `/index.html` verlinken.
