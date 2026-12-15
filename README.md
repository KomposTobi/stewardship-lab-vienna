# Stewardship Lab Vienna – measure, design, tend together

## English

Pick a spot in Vienna (language: EN/DE buttons, or `?lang=en` / `?lang=de` in the URL). The page collects public open data for a 100 × 100 m area right in your browser: land cover and street trees from Stadt Wien, terrain and surface heights from BEV laser scanning. From that it composes a starting state for **SIMILA** and opens it, so you can play through care scenarios. There are also a calibrated example (Tiroler Studentenheim) and four prepared example spots that work when the Vienna data server doesn't answer.

**Please read: what this demo is, and what it is not**
- No calibrated forecast. SIMILA is a learning tool: results show directions and orders of magnitude, not predictions. Most model parameters are assumptions [A], and SIMILA's notice bar shows their share.
- The cards S1–S4 are care and management scenarios, not climate scenarios.
- The model has been calibrated only at the Tiroler Studentenheim (Vienna). Every other starting state is composed automatically from open data and is a rough assumption [A].
- No expert opinion, no planning or legal advice, no basis for permits.
- Trees from the laser scan (nDSM) are estimates (position, height, crown) with unknown species. SIMILA treats them as a cautious generic seed source [A]. Crown width is capped at 1.2 × tree height [A]. You can pick a tree's species before the run in SIMILA's object tab (“Art für die Simulation”). Street and park trees come from the city tree register (Baumkataster); planned trees are left out.
- Placing mode (✚ on the SIMILA map): trees, beds, hedges and benches you place are stored only in your browser, separately for each site; their effect in the model is an assumption [A].
- Scenario cards are worded generally and follow the language chosen on the page (EN/DE); the rest of the SIMILA interface is in German.

**Downloadable single file:** `stewardship-lab-vienna.html` is attached to the [latest release](../../releases/latest). It is one HTML file that also works when opened locally (needs a current browser and internet access for the live data and map tiles).

## Deutsch

Wählen Sie einen Ort in Wien. Die Seite sammelt direkt im Browser offene Daten für eine Fläche von 100 × 100 m: Flächennutzung und Baumkataster der Stadt Wien sowie Gelände- und Oberflächenhöhen aus dem BEV-Laserscan. Daraus stellt sie einen Startzustand für **SIMILA** zusammen und öffnet ihn, sodass Sie Pflegeszenarien durchspielen können. Dazu gibt es ein kalibriertes Beispiel (Tiroler Studentenheim) und vier vorbereitete Beispielorte, die auch funktionieren, wenn der Wiener Datenserver nicht antwortet.

**Bitte lesen: was diese Demo ist und was nicht**
- Keine kalibrierte Prognose. SIMILA ist ein Lernwerkzeug: Die Ergebnisse zeigen Richtungen und Größenordnungen, keine Vorhersagen. Die meisten Modellparameter sind Annahmen [A]; ihren Anteil zeigt das Hinweisfeld in SIMILA.
- Die Karten S1–S4 sind Pflege- und Bewirtschaftungsszenarien, keine Klimaszenarien.
- Kalibriert ist das Modell nur am Tiroler Studentenheim (Wien). Alle anderen Startzustände werden automatisch aus offenen Daten zusammengestellt und sind grobe Annahmen [A].
- Kein Gutachten, keine Planungs- oder Rechtsberatung, keine Grundlage für Genehmigungen.
- Bäume aus dem Laserscan (nDSM) sind Schätzungen (Lage, Höhe, Krone) mit unbekannter Art. SIMILA behandelt sie als vorsichtige generische Samenquelle [A]. Der Kronendurchmesser ist auf das 1,2-Fache der Baumhöhe begrenzt [A]. Die Art eines Baums lässt sich vor dem Lauf im SIMILA-Objekt-Reiter wählen („Art für die Simulation“). Straßen- und Parkbäume stammen aus dem Baumkataster der Stadt Wien; geplante Bäume sind nicht enthalten.
- Platzieren (✚ an der SIMILA-Karte): Gesetzte Bäume, Beete, Hecken und Bänke werden nur in Ihrem Browser gespeichert, getrennt je Standort; ihre Wirkung im Modell ist eine Annahme [A].
- Szenario-Karten sind allgemein formuliert und folgen der auf der Seite gewählten Sprache (EN/DE); die übrige SIMILA-Oberfläche ist deutsch.

**Einzeldatei zum Herunterladen:** `stewardship-lab-vienna.html` hängt am [aktuellen Release](../../releases/latest). Es ist eine einzige HTML-Datei, die auch lokal geöffnet funktioniert (aktueller Browser und Internetzugang für Live-Daten und Kartenkacheln nötig).

## Data sources / Datenquellen

The data keep their own licences; the MIT licence covers only the page code. / Die Daten behalten ihre eigenen Lizenzen; die MIT-Lizenz gilt nur für den Seitencode.

- **Stadt Wien – data.wien.gv.at:** Flächen-Mehrzweckkarte (FMZK), Baumkataster. CC BY 4.0
- **BEV – Bundesamt für Eich- und Vermessungswesen:** ALS DTM/DSM 1 m. CC BY 4.0
- **basemap.at:** background map / Hintergrundkarte. CC BY 4.0
- **GeoSphere Austria:** climate data used in SIMILA / Klimadaten in SIMILA. CC BY 4.0

## Licence / Lizenz

Page code: MIT, see [LICENSE](LICENSE). / Seitencode: MIT, siehe [LICENSE](LICENSE).
