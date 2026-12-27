# TC Netzroller – Tennis Guide mit KI-Platzwart

React-Anwendung eines fiktiven Tennisvereins, entstanden als Einsendeaufgabe 2 und 3 in
**SED502 Frontend Development** (FernFH, WS 2026/27, Gruppenarbeit). Die statische Vereinsseite
aus ESA 1 wurde dafür mit React, TypeScript und React Router neu aufgebaut und um einen
KI-Platzwart erweitert, mit dem Mitglieder Plätze, Trainer und Trainingsgeräte per Chat buchen.
Für ESA 3 kamen Deployment auf Vercel, Code Splitting, verständliche Fehlertexte sowie
Prüfungen zu Responsive Design und Barrierefreiheit dazu.

## Live-Version

**<https://tennis-guide-gamma.vercel.app/>**

Die Anwendung läuft auf Vercel. Der API-Schlüssel für Bruno liegt dort als Umgebungsvariable
`OPENROUTER_API_KEY` und gelangt nie in den Browser (siehe „API-Schlüssel“ und „Technische
Entscheidungen“).

## Für wen ist die App?

Für Vereinsmitglieder und Interessierte des TC Netzroller. Sie finden dort Informationen zum
Verein und zu den Grundlagen des Tennisspiels und buchen Plätze, ohne Formulare auszufüllen.

## Funktionen

- **Startseite** mit Vereinsvorstellung (Plätze, Trainer, Turniere) und dem „Tennis Guide“:
  Grundlagen, Schläge und Training.
- **Platzbuchung mit KI-Platzwart „Bruno“:** Bruno fragt im Chat nacheinander ab, was für die
  Buchung fehlt (Spielen oder Training, Einzel oder Doppel, Tag, Uhrzeit, Platz, Namen, Trainer,
  Geräte) und trägt die Angaben in den Buchungsentwurf ein. Gebucht wird erst, wenn die
  Person auf „Jetzt buchen“ klickt.
- **Streaming:** Brunos Antworten erscheinen Wort für Wort, während sie ankommen. Ein
  Tipp-Hinweis und ein Zeichenzähler (max. 500 Zeichen) begleiten die Eingabe.
- **Antwort-Kacheln:** Statt zu tippen, können Vorschläge von Bruno (Art, Spielform, Termin,
  Trainer, Geräte) angeklickt werden.
- **Prüfung im Code:** Bruno kann sich irren. Darum prüft die App jede Buchung nochmals selbst
  (Zeitraum heute bis +7 Tage, keine vergangene Uhrzeit, Platz, Trainer und Geräte frei,
  Außenplätze bei Regen gesperrt). Schlägt die Prüfung fehl, erfährt Bruno davon und
  schlägt eine Alternative vor.
- **Wetterleiste mit echter Vorhersage** für Wien (Open-Meteo, heute + 7 Tage). Den Ort ändert man in
  `src/daten/verein.ts`. Unter der Leiste steht der Quellenhinweis, den Open-Meteo verlangt (CC BY 4.0). Bei Regen und Schnee sind die
  Außenplätze gesperrt. Beim Laden zeigt die Leiste Platzhalter, bei einem Fehler eine
  verständliche Meldung mit „Nochmal versuchen“. Bruno kennt dieselbe Vorhersage.
- **Eigene Buchungen** werden aufgelistet und lassen sich stornieren.
- **Trainerseite** mit allen Trainern, Fachgebiet und Zeiten und einem Button „Training buchen“.

### Stand der Umsetzung

| Anforderung ESA 2                          | Stand                                                                 |
| ------------------------------------------ | --------------------------------------------------------------------- |
| React + TypeScript + Vite                  | umgesetzt                                                             |
| Mindestens 3 Seiten mit React Router       | umgesetzt (Startseite, Platzbuchung, Trainer)                         |
| Custom Hooks                               | `useAI` und `useWetter` umgesetzt                                     |
| KI-Feature mit Streaming                   | umgesetzt (Bruno über OpenRouter)                                     |
| Externe REST-API mit loading/success/error | umgesetzt (Wetter von Open-Meteo, `useWetter`). Belegung ist Mock    |
| `.env` für den API-Schlüssel               | umgesetzt (`.env.example` als Vorlage)                                |

### Stand der Umsetzung (ESA 3)

| Anforderung ESA 3                                    | Stand                                                                       |
| ---------------------------------------------------- | --------------------------------------------------------------------------- |
| Responsive ab 320 px, kein horizontaler Scrollbalken | umgesetzt, auf allen drei Seiten im Browser gemessen                        |
| Lighthouse Accessibility und Performance ≥ 70        | umgesetzt (siehe Tabelle unten)                                             |
| Semantisches HTML, Alt-Texte, Kontrast (WCAG 2.2 AA) | umgesetzt, keine Bilder ohne Alt-Text, kein Kontrastfehler gemessen         |
| Tastaturbedienung, sichtbarer Fokus                  | umgesetzt (Skip-Link, Fokus nach Seitenwechsel, `:focus-visible`)           |
| Deployment auf Vercel oder Netlify                   | umgesetzt, siehe Live-URL                                                   |
| Fehlerfreier Build                                   | `npm run build` und `npm run lint` laufen ohne Fehler und Warnungen         |
| Umgebungsvariablen in der Plattform                  | `OPENROUTER_API_KEY` in den Vercel-Projekteinstellungen                     |
| SPA-Routing                                          | `vercel.json` mit Rewrite auf `index.html`                                  |
| Code Splitting mit `React.lazy()` (mind. 2 Seiten)   | `PlatzBuchung` und `TrainerUebersicht`                                      |
| Custom Hook in mehreren Komponenten                  | `useDokumentTitel` in allen drei Seiten                                     |
| Benutzerfreundliche Fehlermeldungen                  | `chatFehlertext()` übersetzt API- und Netzwerkfehler in verständliche Sätze |

### Lighthouse-Werte (Live-URL)

Gemessen am 27.12.2026 mit Lighthouse 13.9 (Chrome headless, Standard-Throttling) gegen die
deployte Adresse. Einzelne Läufe schwanken um einige Punkte.

| Seite        | Gerät   | Performance | Accessibility | Best Practices | SEO |
| ------------ | ------- | ----------- | ------------- | -------------- | --- |
| Start        | mobil   | 99          | 100           | 100            | 100 |
| Start        | Desktop | 100         | 100           | 100            | 100 |
| Platz buchen | mobil   | 100         | 100           | 100            | 100 |
| Platz buchen | Desktop | 99          | 100           | 100            | 100 |
| Trainer      | mobil   | 98          | 100           | 100            | 100 |
| Trainer      | Desktop | 100         | 100           | 100            | 100 |

Ein Layout-Sprung beim Nachladen der Seiten (CLS 0,437 auf „Platz buchen“, Desktop) wurde mit
einer Mindesthöhe für `main` behoben (jetzt 0,08). Die `robots.txt` lag zuerst nicht vor, weil
der SPA-Rewrite sie durch die `index.html` ersetzte.

> **TODO vor der Abgabe:** Lighthouse-Screenshot (Performance und Accessibility) aus Chrome
> DevTools hier einfügen, zum Beispiel `docs/lighthouse.png`.

### Screenshots

> **TODO vor der Abgabe:** Screenshots der Startseite, der Platzbuchung und der Trainerseite
> auf Desktop und Mobil in `docs/` ablegen und hier einbinden.

## Voraussetzungen

- Node.js **20.19 oder neuer** (`node -v`, getestet mit Node 22)
- npm 10 oder neuer (`npm -v`)
- Ein kostenloser API-Schlüssel von [OpenRouter](https://openrouter.ai/keys) für Bruno. Die
  Wetter-API [Open-Meteo](https://open-meteo.com) braucht keinen Schlüssel.

## Lokal starten

```bash
git clone git@github.com:AMPFV1/TennisGuide.git
cd TennisGuide
npm install                      # Abhängigkeiten installieren (einmalig)
cp .env.example .env             # Vorlage kopieren und den eigenen Schlüssel eintragen
npm run dev                      # Entwicklungsserver mit Live-Reload
```

Danach im Browser <http://localhost:5173> öffnen.

### API-Schlüssel

Bruno ist ein KI-Chatbot und braucht dafür einen eigenen API-Schlüssel von OpenRouter. Der Schlüssel
gehört **nicht** ins Repository, jede Person legt ihren eigenen an.

**So kommst du an einen Schlüssel**

1. Auf <https://openrouter.ai> ein Konto erstellen (Anmeldung mit E-Mail, Google oder GitHub).
2. Unter <https://openrouter.ai/keys> auf **Create Key** klicken und einen Namen vergeben
   (zum Beispiel `tennisguide`).
3. Den Schlüssel sofort kopieren. Er beginnt mit `sk-or-` und wird nur einmal angezeigt.
4. In `.env` eintragen (die Datei entsteht durch `cp .env.example .env`):

   ```bash
   OPENROUTER_API_KEY=sk-or-...
   ```

5. Den Entwicklungsserver neu starten, denn Vite liest `.env` nur beim Start.

Der Schlüssel hat bewusst **kein** `VITE_`-Präfix: Der Browser ruft nur `/api/chat` auf. Lokal leitet
der Vite-Dev-Server die Anfrage mit dem Schlüssel an OpenRouter weiter, auf Vercel übernimmt das die
Funktion `api/chat.ts` (Umgebungsvariable `OPENROUTER_API_KEY` in den Projekteinstellungen). So
steht der Schlüssel nie im JavaScript der Seite.

Die Datei `.env` im Projektstamm ist über `.gitignore` vom Repository ausgeschlossen und wird
**nicht** eingecheckt. Den Schlüssel auch nicht in Chats, Screenshots oder Issues teilen.

Bruno nutzt das kostenlose Modell `nvidia/nemotron-3.5-super-vl:free`. Kostenlose Modelle haben
Anfragegrenzen. Kommt der Hinweis, Bruno habe gerade viel zu tun, kurz warten und es erneut
versuchen. Ob ein `:free`-Modell aktuell verfügbar ist, steht auf <https://openrouter.ai/models>.

Ohne Schlüssel startet die App trotzdem, Bruno antwortet dann mit einer Fehlermeldung.

## Build und Vorschau

```bash
npm run build      # Typprüfung (tsc -b) und Produktions-Build nach dist/
npm run preview    # liefert dist/ lokal aus (ohne /api/chat, Bruno braucht npm run dev oder Vercel)
```

| Script            | Wirkung                                              |
| ----------------- | ---------------------------------------------------- |
| `npm run dev`     | Vite-Entwicklungsserver auf Port 5173                |
| `npm run build`   | `tsc -b` und danach `vite build` nach `dist/`        |
| `npm run preview` | Vorschau des Builds auf Port 4173                    |
| `npm run lint`    | Prüfung mit Oxlint                                   |

## Projektstruktur

```text
index.html                     Einstieg der Single-Page-Anwendung
vercel.json                    SPA-Rewrite: jede URL liefert index.html
api/chat.ts                    Vercel-Funktion: Proxy zu OpenRouter, hält den API-Schlüssel
src/main.tsx                   Start von React, BrowserRouter
src/App.tsx                    Navigation und Routen (PlatzBuchung und Trainer per React.lazy)
src/seiten/                    Startseite, PlatzBuchung, TrainerUebersicht (Seiten der Routen)
src/komponenten/               Navigation, Chatbox, NachrichtBlaeschen, KachelListe,
                               BuchungsEntwurf, BuchungsListe, WetterLeiste, Ladeanzeige
src/hooks/useAI.ts             Custom Hook: Chatverlauf, Streaming-Status, Fehler
src/hooks/useWetter.ts         Custom Hook: Wettervorhersage mit loading/success/error
src/hooks/useDokumentTitel.ts  Custom Hook: Seitentitel pro Seite (in allen Seiten genutzt)
src/utils/aiStream.ts          Streaming-Aufruf an /api/chat (fetch, SSE)
src/utils/fehlertext.ts        ApiFehler und chatFehlertext(): verständliche Fehlermeldungen
src/utils/wetterApi.ts         Abruf der Open-Meteo-Vorhersage, Umrechnung der Wettercodes
src/utils/brunoPrompt.ts       System-Prompt für Bruno (Datum, Wetter, Belegung, Regeln)
src/utils/datenblock.ts        liest den versteckten JSON-Block aus Brunos Antwort
src/utils/verfuegbarkeit.ts    Prüfung: Zeitraum, Platz, Trainer, Geräte, Wetter
src/utils/formatierung.ts      Formatierung von Datum, Uhrzeit, Buchungsart
src/typen/                     Interfaces und Union-Typen (Buchung, Platz, Trainer, Nachricht)
src/daten/                     Plätze, Trainer, Geräte sowie Mock-Daten für die Belegung
```

## Technische Entscheidungen

- **Vite mit React und TypeScript.** `tsc -b` läuft im `strict`-Modus mit `noUnusedLocals` und
  `noUnusedParameters`, `npm run build` bricht bei Typfehlern ab.
- **Funktionale Komponenten mit typisierten Props.** Props, Zustände und Ereignisse sind über
  Interfaces und Union-Typen (`Kachel`, `Buchungsentwurf`) beschrieben.
- **Zustand im Seitenkomponenten-Baum.** `PlatzBuchung` hält Entwurf, Buchungen und Kacheln.
  Die Kinder (`Chatbox`, `KachelListe`, `BuchungsEntwurf`) sind reine Anzeige und melden
  Ereignisse über Callbacks nach oben. Der Chat läuft in `PlatzBuchung`, damit Bruno die
  eigenen Buchungen kennt.
- **Immutabilität.** Listen und Entwürfe werden beim Ändern neu erzeugt (Spread, `filter`),
  nie direkt verändert. Beim Streaming wird nur die letzte Nachricht ersetzt.
- **Custom Hook `useAI`.** Kapselt Verlauf, Streaming-Status, Fehler und Zurücksetzen und ist
  nicht an Bruno gebunden. Die Seite übergibt System-Prompt und einen Callback, der aufgerufen
  wird, wenn die Antwort vollständig ist.
- **Wetter-API mit drei Zuständen.** `useWetter` lädt die Vorhersage mit `fetch` und `AbortController`
  und leitet `loading`, `success` und `error` aus dem Ergebnis ab. Die Antwort wird geprüft, bevor
  sie verwendet wird. Fehlt die Vorhersage, sperrt der Code keine Plätze und Bruno sagt das ehrlich.
- **Streaming per `fetch` und `ReadableStream`.** Die Server-Sent-Events der API werden
  zeilenweise gelesen und Chunk für Chunk an den Hook weitergegeben.
- **Strukturierte Antwort.** Bruno hängt an jede Antwort einen `<daten>`-Block mit JSON an
  (Entwurf und Kacheln). Der Block wird im Chat ausgeblendet, auch während er noch ankommt, und
  vom Code ausgelesen.
- **KI schlägt vor, Code entscheidet.** Jede Buchung wird vor dem Speichern in
  `verfuegbarkeit.ts` nochmals geprüft, ohne sich auf Brunos Angaben zu verlassen.
- **API-Schlüssel nur auf dem Server.** Der Browser ruft `/api/chat` auf. Auf Vercel nimmt die
  Funktion `api/chat.ts` die Anfrage an, prüft sie (nur POST, Rollen, Länge), setzt Modell und
  Schlüssel und reicht den Stream unverändert zurück. Lokal führt ein Plugin in `vite.config.ts`
  dieselbe Funktion aus. Ein `VITE_`-Schlüssel wäre im JavaScript für alle lesbar. Offen:
  Die Funktion ist öffentlich und hat kein Rate-Limit pro IP, deshalb sollte am OpenRouter-Schlüssel
  ein Ausgabenlimit stehen.
- **SPA-Routing.** `vercel.json` leitet alle Pfade auf `index.html`, damit ein Direktaufruf von
  `/plaetze` oder `/trainer` nicht mit 404 endet. Unbekannte Pfade landen per React Router auf
  der Startseite.
- **Code Splitting.** `PlatzBuchung` und `TrainerUebersicht` werden mit `React.lazy` erst bei
  Aufruf geladen, `Suspense` zeigt `Ladeanzeige`. Das Start-Bundle sank dadurch von 294 auf 266 kB.
  Weil `main` beim Nachladen kurz fast leer war, sprang die Fußzeile (CLS 0,437). Eine
  Mindesthöhe für `main` löst das.
- **Verständliche Fehlertexte.** `aiStream.ts` wirft einen typisierten `ApiFehler` mit
  Statuscode, `chatFehlertext()` macht daraus einen Satz (429: Bruno hat viel zu tun, 5xx:
  Störung, `TypeError`: keine Verbindung). Rohtexte wie „API Fehler: 429“ erreichen die
  Oberfläche nicht.
- **Semantisches HTML und Barrierefreiheit.** `header`, `nav`, `main`, `section`, `article`,
  `aria-label` an Navigation und Bereichen, Text nur für Screenreader über `.visuell-versteckt`.

## Bedacht, aber nicht umgesetzt

Für einen echten Einsatz im Verein wären noch nötig:

**Benutzer**
- Benutzeranmeldung für Mitglieder
- Rollen (Mitglied, Trainer, Platzwart, Vorstand)
- Regeln für Gäste

**Daten**
- Echte Datenbank mit Backend statt Mock-Daten und React-State
- Doppelbuchungen am Server verhindern

**Vereinsbetrieb**
- Buchungsbestätigung per E-Mail
- Stornoregeln, Kontingente und Warteliste
- Gebühren für Halle, Trainer und Gäste
- Verwaltung für den Platzwart (Plätze sperren, Turniere eintragen)
- Arbeitstage und Urlaub der Trainer

## Aufgabenverteilung

| Person          | Aufgaben                                                                                                                                                                            |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Jürgen          | Projektaufbau (Vite, React, Router), Startseite und Styling aus ESA 1, Platzbuchung, `useAI`-Hook und Streaming, Bruno-Prompt, Datenblock, Verfügbarkeitsprüfung, Kacheln, Chatbox  |
| Mathias Rangger | README (Aufbau, Stand der Umsetzung, Anleitung für den API-Schlüssel, `.env.example`); Überarbeitung der Oberfläche (Farbschema mit WCAG-AA-Kontrast, Layout, mobile Ansicht, sichtbarer Fokus, Skip-Link, Footer); Wetter-API mit `wetterApi.ts` und `useWetter`-Hook (loading/success/error, Wetterleiste, Sperre der Außenplätze bei Regen und Schnee, Wetterort und Quellenhinweis); verständliche Fehlermeldung im Chat; Seitentitel pro Seite (`useDokumentTitel`); Fokus nach Seitenwechsel; `strict` und `.gitignore`. **ESA 3:** Deployment auf Vercel (`vercel.json`, Umgebungsvariable), Proxy `api/chat.ts` mit Dev-Server-Plugin, Code Splitting mit `React.lazy`, `ApiFehler` und `chatFehlertext()`, Lighthouse-Messungen auf der Live-URL, Behebung von Layout-Sprung und `robots.txt`, README für ESA 3 |

> **TODO:** Jürgens Anteil an ESA 3 (zum Beispiel Responsive Design und Barrierefreiheit) hier
> in der Zeile „Jürgen“ ergänzen.

## Einsatz von KI

### In der Anwendung

| Tool                | Modell                               | Zweck                                                                                       |
| ------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------- |
| OpenRouter (API)    | `nvidia/nemotron-3.5-super-vl:free`  | Platzwart „Bruno“: führt das Buchungsgespräch, beantwortet Tennisfragen, liefert Vorschläge |

Das Modell wird mit einem System-Prompt gesteuert, der Datum, Uhrzeit, Wetter, Plätze, Trainer,
Geräte und die belegten Zeiten enthält. Ergebnis: Bruno führt durch die Buchung, die Gültigkeit
prüft der Code (siehe oben).

### Bei der Entwicklung

| Person          | Tool / Modell | Art der Nutzung |
| --------------- | ------------- | --------------- |
| Jürgen          | Claude Code, Claude Opus 5.5 | Hilfe bei der Fehlersuche und Fehlerbehebung, bei Problemlösungen sowie Lösungsvorschläge |
| Mathias Rangger | Claude Code, Claude Sonnet 5.5 | Unterstützung bei Planung und Umsetzung meiner oben genannten Änderungen (Code, Stylesheet und README-Texte) sowie bei der Prüfung von Build und Browser-Verhalten. Jede Änderung wurde mir vor dem Commit gezeigt und von mir freigegeben. Für ESA 3 zusätzlich: Einrichtung von Vercel, Proxy-Funktion, `React.lazy`, Fehlertexte, Lighthouse-Messungen und Fehlersuche (Layout-Sprung, `robots.txt`) sowie die README-Ergänzungen. Die Messwerte stammen aus echten Läufen gegen die Live-URL. |

## Persönlicher Rückblick

Maximal 200 Wörter pro Person: Was habe ich in diesem Semester gelernt, und was würde ich beim
nächsten Projekt anders machen?

### Jürgen

> **TODO:** Rückblick eintragen.

### Mathias Rangger

> **TODO:** Rückblick eintragen.

## Hinweis

Der TC Netzroller ist ein fiktiver Verein. Namen von Trainern und Mitgliedern in den
Beispieldaten sind frei erfunden.
