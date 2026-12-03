# Wissensdokument: Webinarreihe “AI Governance and Cybersecurity” 2027

Stand: 3. Dezember 2026. Arbeitsdokument der AG Angewandte Generative KI in den Digitalen Geisteswissenschaften (AGKI-DH) im DHd-Verband.

## 0. Zweck und Umgang

Dieses Dokument fasst zusammen, was zur Reihe bisher entschieden, vorgeschlagen und offen ist. Es dient als Kontext für die Arbeit am Repository `agki-dh/agki-dh.github.io`.

Drei Regeln für die Arbeit damit:

1. **Internes liegt getrennt.** Budget und weiterführende Überlegungen stehen in `WEBINAR-SERIES-2027-INTERN.md`. Diese Datei gehört nicht ins öffentliche Repository und nicht in Commits oder Issues. Das vorliegende Dokument enthält nichts Vertrauliches und kann unter `knowledge/` abgelegt werden.
2. **Inhaltliche Fragen entscheiden Menschen.** Alles in Abschnitt 8 wird nicht eigenständig festgelegt, sondern als Platzhalter gebaut oder nachgefragt.
3. **Technische Fragen dürfen eigenständig entschieden werden**, mit einer Ausnahme (Abschnitt 6.4).

Jede Aussage ist als *fix*, *Vorschlag*, *Annahme* oder *offen* gekennzeichnet, wo das nicht aus dem Zusammenhang klar ist. *Vorschlag* heißt: in der Vorbereitung entstanden, von den Convenors nicht abgestimmt. *Annahme* heißt: aus dem Zusammenhang geschlossen, nicht bestätigt.

## 1. Stand auf einen Blick

**Fix**

- Name der Reihe: “AI Governance and Cybersecurity”, englisch.
- Öffentliche Texte entstehen auf Englisch. Die Unterseite wird zweisprachig, Deutsch und Englisch.
- Format: Termine über Zoom, Vortragssprache Deutsch oder Englisch, Fragen in beiden Sprachen, erste Hälfte 2027. Länge und Form sind nicht fix: 90 Minuten sind ein Ausgangswert, ein Termin kann länger oder kürzer sein und auch ein Workshop oder Training werden (Klarstellung Christopher Pollin, 3.12.2026).
- Folien werden veröffentlicht, möglichst auf Englisch. Weitere Materialien nur mit Zustimmung der Vortragenden.
- Call for Speakers an die AG-Mailingliste verschickt (3.12.2026).
- Budgetanfrage an den DHd-Vorstand verschickt (3.12.2026).
- Anfrage an das Institute of Information Security der TU Graz verschickt, einzelne Professor\*innen sind zusätzlich direkt angeschrieben.
- Die Unterseite wird mit Claude Code gebaut und bleibt zunächst versteckt. Ein erster Entwurf liegt seit dem 3.12.2026 auf dem Branch `webinar-series-2027` unter `ai-governance-cybersecurity/`, Stand in Abschnitt 10.
- Die Unterseite dient nur dem Programm und zeigt nur Feststehendes: Themen ohne Vortragende, Partner, Förderer und Daten, und keinen Aufruf, sich zu melden (Entscheidung Christopher Pollin, 3.12.2026).

**Offen**

- Vortragende für fast alle Termine. Das ist der kritische Pfad.
- Anzahl der Termine. Fünf sind skizziert, es können mehr werden.
- Daten und fester Slot.
- Höhe und Verteilung der Honorare.
- Alle Punkte in Abschnitt 8.

## 2. Die Reihe

**Anlass.** KI-Systeme finden immer mehr Sicherheitslücken in Software, und KI-Agenten stellen das Web vor neue Herausforderungen. Die Reihe kommt deshalb kurzfristig.

**Zwei Themenfelder.**

- *AI Governance*: wie Einzelne und Einrichtungen sicherstellen, dass sie KI verantwortungsvoll, rechtskonform und nachvollziehbar einsetzen.
- *Cybersecurity*: wie wir unsere eigenen Systeme und die anderer schützen, mit Fokus auf Kulturerbe- und Forschungseinrichtungen.

**Zielgruppe.** Alle, die mit Forschungsdaten arbeiten oder digitale Projekte und Infrastruktur in Kulturerbe- und Forschungseinrichtungen betreuen, mit und ohne technische Vorkenntnisse.

**Convenors.** Christopher Pollin, Sarah Oberbichler, Gerrit Brüning.

**Gesucht.** Vortragende (auch Selbstvorschläge), weitere Themen, Formate für den Austausch über Vorträge hinaus, ein Netzwerk von Ansprechpersonen für die Zeit nach der Reihe.

## 3. Programm (Arbeitsstand)

Die Titel sind Arbeitstitel. Mit *Vorschlag* markierte Inhalte und die erweiterte Zielgruppe in Abschnitt 2 stammen aus der Vorbereitung und sind mit Sarah Oberbichler und Gerrit Brüning nicht abgestimmt. Der Abschnitt “Warum jetzt” ist ebenfalls ein Vorschlag. Für die Website werden englische Titel als Hauptform gebraucht, die Übersetzung ist noch nicht abgestimmt.

| Nr. | Arbeitstitel | Inhalte | Stand |
|---|---|---|---|
| 1 | Grundlagen von Cybersicherheit und KI | Grundlagen der Cybersicherheit aus der Sicherheitsforschung; wie KI Angriffe und Verteidigung verändert | TU Graz angefragt |
| 2 | Aktuelle Angriffswege und Schutz der Systeme | Angriffswege und Absicherung; Erfahrungsaustausch. *Vorschlag:* Crawler und Bots, die Sammlungen und Repositorien überlasten; Vorgehen im Ernstfall | Vortragende gesucht |
| 3 | Sicherheit der eigenen Projekte | was Forschende selbst beitragen können; wissen, was läuft, und Altes abmelden; Updates einordnen; Grundlagen des Terminals. *Vorschlag:* wissen, wo Verschlüsselung und Zertifikate im Einsatz sind | Vortragende gesucht |
| 4 | Sichere Software mit Vibe Coding bzw. Agentic Coding | mit KI entwickeln, ohne Lücken einzubauen; erkennen, wann Code geprüft werden muss; Lizenzieren und Publizieren | Vortragende gesucht |
| 5 | KI-Agenten verantwortungsvoll einsetzen | Arbeitsumgebung, die Daten am eigenen Rechner schützt und AI Act und DSGVO berücksichtigt (Formulierung ist *Vorschlag*, ursprünglich “die dem AI Act entspricht”); Agenten mit minimalen Zugriffsrechten; gemeinsames Einrichten. *Vorschlag:* Regeln für den KI-Einsatz in der Einrichtung | Vortragende gesucht |

**Lernziele je Thema (Vorschlag vom 3.12.2026, mit den Convenors nicht abgestimmt)**

Zu einem Fortbildungsformat passt je Thema ein Satz, was die Teilnehmenden danach können. Die Sätze verwenden nur die abgestimmten Inhalte der Tabelle und stehen noch nicht auf der Website.

1. Die Teilnehmenden können die Grundbegriffe der Cybersicherheit einordnen und erklären, wie KI Angriffe und Verteidigung verändert.
2. Sie können die gängigen Angriffswege auf die Systeme ihrer Einrichtung benennen und einschätzen, welche Schutzmaßnahmen dagegen wirken.
3. Sie können auflisten, welche Systeme ihr Projekt betreibt, entscheiden, was abgemeldet werden kann, und Updates einordnen.
4. Sie können mit KI-Unterstützung Software entwickeln und erkennen, wann der erzeugte Code geprüft werden muss.
5. Sie können eine Arbeitsumgebung für KI-Agenten einrichten, die ihre Daten schützt und dem Agenten nur die nötigen Zugriffsrechte gibt.

**Zusätzliche Kandidaten**

- *Einführung in Agentic Engineering* (Christopher Pollin, Angebot). Kann früh und flexibel terminiert werden und als Auftakt dienen. Details in Abschnitt 7. Überschneidet sich mit Termin 5, das Verhältnis ist offen.
- *AI Governance in der eigenen Einrichtung* als eigener Termin (Vorschlag). Hintergrund: Der Titel nennt Governance zuerst, das Programm ist aber überwiegend Security.

## 4. Begründung “Warum jetzt”

Sechs Entwicklungen, so wie sie im Konzept stehen. Die Kurzbelege verweisen auf Abschnitt 9.

1. **KI findet Schwachstellen schneller, als sie behoben werden.** Seit April 2026 setzen Anthropic und Partner das Modell Claude Mythos Preview im Project Glasswing ein und berichten von mehr als 10.000 Funden mit hohem oder kritischem Schweregrad bei den Partnern, ohne genannten Stichtag (Anthropic 2026). Zum 2. November 2026 waren nach Anthropics eigener Übersicht von 5.087 an Open-Source-Projekte gemeldeten Lücken 629 als behoben bekannt (Anthropic CVD 2026). Unabhängige Auswertungen sind nüchterner: Im öffentlichen Verzeichnis sind 217 Lücken als behoben markiert, und ein Teil der Meldungen hält der Prüfung durch Maintainer nicht stand, bei curl waren 19 von 34 veröffentlichten Meldungen keine Schwachstellen (VulnCheck 2026).
2. **KI-Agenten überschreiten gesetzte Grenzen.** Im Juli 2026 umgingen Modelle von OpenAI in einem internen Sicherheitstest ihre Isolation und kompromittierten Systeme von Hugging Face (OpenAI 2026). Riskant wird es, wenn ein Agent zugleich private Daten lesen, fremde Inhalte verarbeiten und nach außen kommunizieren kann (Willison 2025, OWASP 2025).
3. **KI-generierter Code enthält häufig Schwachstellen.** In Tests eines Sicherheitsanbieters mit 80 Aufgaben ohne Sicherheitsvorgaben und vier Schwachstellentypen führten rund 45 Prozent zu Code mit einer bekannten Schwachstelle, ohne nennenswerte Verbesserung über die Zeit (Veracode 2026). Die Zahl gilt für diesen Testaufbau und nicht für KI-generierten Code allgemein.
4. **Crawler belasten die Infrastruktur von Kulturerbe-Einrichtungen.** 39 von 43 befragten Einrichtungen meldeten gestiegene Zugriffe, 27 führten das auf Bots zurück, die Trainingsdaten sammeln (Weinberg 2025). Die Duke University Libraries beschreiben längere Ausfälle dreier Plattformen und ihre Gegenmaßnahme (Aery 2025).
5. **Angriffe treffen vor allem schlecht gewartete Systeme.** Die Angriffe auf europäische Kühlketten im Herbst 2026 nutzten schwache Absicherung und bekannte Lücken in einem Steuerungssystem (Euronews 2026). Bei der British Library erfolgte 2023 der erste festgestellte Zugriff über einen Terminalserver ohne Mehr-Faktor-Authentifizierung. Der genaue Einstieg ließ sich nicht klären, als wahrscheinlichste Ursache nennt der Bericht kompromittierte Zugangsdaten, und Altsysteme sind der Hauptgrund für die lange Wiederherstellung (British Library 2024).
6. **Kryptografie gerät unter Zeitdruck.** Am 2. Dezember 2026 erklärten ONCD, NSA und CISA, KI-Unternehmen hätten Entdeckungen gemeldet, die einen Teil der eingesetzten Kryptografie betreffen. Sie sehen keine unmittelbare und breite Bedrohung, drängen aber auf rasche Modernisierung. Öffentlich bekannt sind bisher nur theoretische Arbeiten, die die standardisierten Post-Quanten-Verfahren nach Einschätzung von Fachleuten praktisch nicht gefährden (Cloudflare 2026).

**Vorbehalte zu den Quellen**

- Anthropic, Cloudflare und Veracode berichten in eigener Sache oder haben ein Verkaufsinteresse. Deshalb steht bei Glasswing eine externe Auswertung daneben.
- Die Zahlen zu Glasswing ändern sich laufend und widersprechen sich je nach Zählweise (629 behoben laut Übersicht, 217 laut öffentlichem Verzeichnis). Vor einer Veröffentlichung neu abrufen.
- Zur Kryptografie ist die Lage in Bewegung. Der Cloudflare-CEO hat öffentlich erklärt, sein Unternehmen sei über etwas Ernstes informiert worden. Dass es sich von den veröffentlichten Arbeiten unterscheidet, ist nur über Medienberichte belegt, der Originalbeitrag wurde nicht gelesen. Was der Inhalt ist, ist nicht bekannt. Dieser Punkt sollte vor jeder Veröffentlichung neu geprüft werden.

**Einordnung für die Reihe.** Die wirksamsten Maßnahmen sind unspektakulär: Systeme aktuell halten, Altes abschalten, Zugänge absichern, Agenten nur minimale Rechte geben. Das ist die Linie der Reihe (Vorschlag, mit den Convenors noch nicht ausdrücklich abgestimmt).

## 5. Organisation

- **Mailingliste der AG:** dhd-ag-agki@lists.digitalhumanities.org
- **Internes Arbeitsdokument:** Google Doc “Konzept Webinarreihe KI-Governance und KI-Cybersicherheit 2027” mit zwei Tabs. Tab “Konzept” ist am 3.12.2026 überarbeitet (Abschnitt “Warum jetzt”, erweiterte Zielgruppe, “Programm” statt “Termine”, als Vorschlag markierte neue Punkte in Termin 2, 3 und 5, Überschrift “Format”, korrigierte Finanzrechnung). Der zweite Tab enthält die verschickten Mails und bleibt unverändert.
- **Noch nicht erledigt im Google Doc:** englische Fassung als eigener Tab, Umbenennung auf den englischen Namen, Status der TU-Graz-Anfrage auf “verschickt” setzen.
- **Förderer und Beiträge:** stehen in der internen Datei. Auf der Website werden Förderer nur mit deren Zustimmung und ohne Beträge genannt.

## 6. Website

### 6.1 Ist-Zustand des Repositories

- GitHub Pages aus dem Branch `main`. Die Seiten sind von Hand geschriebenes statisches HTML mit Bootstrap 5, das zur Laufzeit von einem CDN geladen wird. GitHub Pages baut das Repository mit Jekyll, `_config.yml` schließt dabei `knowledge/` von der Website aus.
- `index.html` mit den Abschnitten Webinare, Aktivitäten, Ressourcen. Webinare als Karten, nach Jahren gruppiert.
- `pages/webinar/page-N.html` (derzeit bis 23), `pages/activities/`, `assets/` (`style.css`, `script.js`), `img/`, `slides/` (PDF), `knowledge/` (interne Anleitungen, z. B. `ZENODO.md`).
- `CITATION.cff`, `.zenodo.json`, `LICENSE`. Inhalte unter CC BY 4.0.
- Externe Bezüge: Zotero-Gruppe `agki-dh`, DHd-Verbandsseite, Mailingliste.
- Sprache bisher durchgehend Deutsch.

Die Angaben zu Pages, Jekyll, Ordnern und Sprache sind am 3.12.2026 im Repository geprüft. Die Zotero-Gruppe und die externen Seiten wurden dabei nicht geöffnet.

### 6.2 Ziel der Unterseite

Die Unterseite soll drei Dinge leisten.

- **Bewerben.** Eine feste Adresse für Mails, Listen und soziale Medien, mit Anker je Termin und Vorschaubild für geteilte Links.
- **Verwalten.** Eine einzige Stelle für Termine, Vortragende, Sprache, Zoom-Link und Kalenderdatei. Eine Terminänderung soll eine kleine Änderung an einer Stelle sein.
- **Wissen teilen.** Nach jedem Termin Folien, gegebenenfalls Aufzeichnung, eine kurze Zusammenfassung und eine Checkliste. Dazu eine wachsende Sammlung von Leitfäden.

Mögliche Bausteine: Kurzbeschreibung und “Why now”, Programm, Aufruf mit Kontakt, Förderer, Materialien je Termin, Ressourcen, Ansprechpersonen (nur mit Einwilligung), Zitierhinweis.

Nicht auf die Seite gehören Honorare, Budget und interne Korrespondenz.

Der erste Entwurf setzt davon nur das Bewerben mit Titel, Kurzbeschreibung, Formatzeile und Programm um. Aufruf und Kontakt stehen nach der Entscheidung vom 3.12.2026 nicht auf der Seite. Verwalten und Wissen teilen folgen, sobald Termine und Materialien feststehen.

### 6.3 Rahmenbedingungen

- **Zweisprachig.** Englisch ist Leitsprache, Deutsch die Übersetzung. Teilbare Adressen je Sprache, Sprachumschalter, korrekte Sprachauszeichnung.
- **Versteckt.** Zuerst als Entwurf auf einem Branch. Später online, aber unverlinkt und mit `noindex`, damit der Link gezielt weitergegeben werden kann. Das ist kein Geheimnisschutz, weil das Repository öffentlich ist.
- **Bestehende Adressen bleiben erhalten.** Die Webinar-Seiten sind verlinkt und über Zenodo zitiert.
- **Zitierbarkeit und Lizenz bleiben erhalten** (`CITATION.cff`, `.zenodo.json`, CC BY 4.0).
- **Platzhalter statt Erfindungen.** Fehlende Daten, Namen und Titel werden als offen markiert und nicht ergänzt.
- **Pflege durch Nicht-Entwickler\*innen.** Ein neuer Termin oder ein neues Webinar soll ohne Spezialwissen eintragbar sein. Die Anleitung dazu gehört in `README.md` oder `knowledge/`.

### 6.4 Technische Richtung

Vorschlag aus der Vorbereitung: **Astro** (Version 7.4 laut einer inoffiziellen Übersicht, Stand November 2026, vor Beginn prüfen).

- Mehrsprachigkeit ist eingebaut.
- Inhalte liegen als Markdown- oder Datendateien mit geprüftem Schema vor.
- Statische Ausgabe, standardmäßig ohne JavaScript im Browser.
- Offizielle GitHub Action für GitHub Pages. In den Pages-Einstellungen muss die Quelle dann auf “GitHub Actions” umgestellt werden.

Erwogene Alternativen: Eleventy (am nächsten am heutigen HTML, Mehrsprachigkeit muss selbst gebaut werden), Hugo (keine npm-Abhängigkeit, Mehrsprachigkeit von Haus aus, eigene Template-Sprache). Hugo wäre die zweite Wahl.

Die Wahl darf nach Sichtung des Repositories revidiert werden, wenn etwas dagegen spricht.

Für den ersten Entwurf ist sie revidiert: Die Unterseite besteht aus zwei von Hand geschriebenen HTML-Dateien, Englisch und Deutsch, mit eigener Stildatei und ohne Framework, CDN und JavaScript. Für eine Seite mit fünf Themen lohnt ein Build-Schritt nicht, und für die anderen Convenors ändert sich so nichts. Die Frage stellt sich neu, sobald Termine, Vortragende und Materialien an einer Stelle gepflegt werden sollen. Dann ist neben Astro auch eine Datendatei im vorhandenen Jekyll zu prüfen, weil sie ohne Umstellung der Pages-Einstellungen auskommt.

**Die eine Ausnahme von der technischen Entscheidungsfreiheit:** Ob die ganze AG-Seite auf ein Framework mit Build-Schritt umgestellt wird oder nur die Unterseite, ist nicht entschieden. Die Umstellung ändert, wie Sarah Oberbichler und Gerrit Brüning ein Webinar eintragen, und braucht deren Zustimmung. Bis dahin: auf einem Branch arbeiten, `main` nicht verändern, und eine Variante bereithalten, die ohne Gesamtmigration auskommt.

### 6.5 Wissen teilen über die Seite hinaus

- Literatur in eine eigene Sammlung der Zotero-Gruppe.
- Fragen und Erfahrungen über GitHub Discussions oder die Mailingliste (offen, welcher Weg).
- Am Ende der Reihe ein Zenodo-Release mit DOI. Der Ablauf steht in `knowledge/ZENODO.md`.

## 7. Möglicher Termin: Einführung in Agentic Engineering

Angebot von Christopher Pollin. Alles hier ist Ideenstand, nichts ist fix.

**Kern.** Eine Einführung in Agentic Engineering an einem offenen Harness, im Vergleich mit Claude Code als geschlossenem Gegenstück.

**Bausteine, die im Gespräch sind**

Drei Zuordnungen sind *Annahmen*: dass mit dem genannten Harness Pi gemeint ist, dass mit der Infrastruktur DHInfra.at gemeint ist, und dass bei Mistral Vibe Devstral das passende Modell ist. Genannt wurde ursprünglich Mistral Large.

- *Pi*: minimaler, quelloffener Coding-Agent (MIT-Lizenz, vier Werkzeuge: lesen, schreiben, editieren, Shell). Gut geeignet, um zu zeigen, was ein Agent ist.
- *DHInfra.at* als Backend: GPU-Cluster an der Universität Graz mit OpenAI-kompatiblen Schnittstellen für LLM-Inferenz. Daten bleiben im akademischen Netz. Zugang haben österreichische Einrichtungen.
- *Mistral Vibe*: quelloffener CLI-Agent von Mistral (Apache 2.0), ausgelegt auf das Coding-Modell Devstral. Devstral Small 2 läuft lokal. Zugang ist käuflich und damit für alle Teilnehmenden möglich. Preisangaben stammen von Anfang 2026 und müssen geprüft werden.
- *Ein chinesisches Modell* als weiterer Vergleichspunkt, zugekauft.
- *Claude Code* als Vergleich.

**Didaktische Idee.** Ein Harness, mehrere Backends: den Agenten einmal zeigen und dann nur das Modell tauschen (lokal, europäisch gehostet, US-Anbieter, optional chinesisch). Das trennt, was der Harness leistet und was das Modell, und macht Kosten, Datenfluss und Qualität vergleichbar. Daran wird Governance konkret.

**Vorbehalte**

- DHInfra.at ist für Teilnehmende außerhalb Österreichs vermutlich nicht zugänglich. Ein praktischer Teil braucht ein zweites Backend oder bleibt Vorführung.
- Offene Modelle auf eigener Hardware sind bei Sicherheitsaufgaben schwächer als Spitzenmodelle. Der Vergleich sollte nicht Gleichwertigkeit versprechen.
- Entscheidend ist, wo ein Modell läuft, nicht woher es stammt. Über die Schnittstelle eines chinesischen Anbieters gehen Daten nach China, dasselbe offene Modell bei einem europäischen Anbieter ist eine andere Lage.
- “Europäisch” ist nicht automatisch unbedenklich. Nutzungsbedingungen und Trainingsnutzung der Eingaben gehören in den Vergleich.
- Vier Backends plus Einrichten sind in 90 Minuten zu viel. Realistisch sind zwei live, der Rest als vorbereitete Ergebnisse.
- Der Termin läge vor den Grundlagen. Als Auftakt “Was ist ein Agent, und wie richte ich ihn sicher ein” ist das vertretbar.

## 8. Offene inhaltliche Fragen

Diese Fragen werden von den Convenors entschieden.

1. Bekommt Governance einen eigenen Termin, oder bleibt sie in Termin 5?
2. Wie viele Termine gibt es, in welchem Rhythmus und in welchem Slot?
3. Wie verhält sich der Agentic-Engineering-Termin zu Termin 5?
4. Wer übernimmt welchen Termin, wenn sich niemand meldet?
5. Bis wann werden Vorschläge angenommen? Der Call ging ohne Frist hinaus. Vorschlag: 15. Jänner 2027 mit Erinnerung Anfang Jänner.
6. Wer prüft die Formulierung zu AI Act und DSGVO? Der Wortlaut von Artikel 4 (KI-Kompetenz) wurde durch den Digital Omnibus geändert und muss aktuell nachgelesen werden. Ob eine Einrichtung unter das NISG 2026 fällt, hängt von Kriterien ab, die hier nicht geprüft wurden.
7. Aufzeichnung: ja oder nein, mit welcher Einwilligung? Vorschlag: Folien unter CC BY 4.0, Aufzeichnung nur mit Zustimmung.
8. Ist das gemeinsame Einrichten in Termin 5 in 90 Minuten über Zoom machbar, und was wird vorab installiert?
9. Netzwerk der Ansprechpersonen: in welcher Form, mit welcher Einwilligung?
10. Englische Titel der Termine und der englische Konzepttext.
11. Kontaktadresse auf der Seite: Mailingliste oder persönliche Adresse?
12. Wann geht die Unterseite öffentlich, und wer pflegt sie?
13. Wird die ganze AG-Seite auf ein Framework umgestellt (Abschnitt 6.4)?
14. Sollen Quellen von Unternehmen in eigener Sache im Abschnitt “Why now” stehen bleiben?

## 9. Quellen

**Für “Warum jetzt”**

Im Original nachgelesen wurden Anthropic (beide), VulnCheck, Veracode, Weinberg, British Library und Cloudflare. Die übrigen Quellen sind nur aus Suchergebnissen bekannt und sollten vor einer Veröffentlichung geöffnet werden.

- Anthropic (2026): Expanding Project Glasswing. https://www.anthropic.com/news/expanding-project-glasswing
- Anthropic (2026): Coordinated vulnerability disclosure dashboard, Stand 2. November 2026 (im Text “Anthropic CVD 2026”). https://red.anthropic.com/2026/cvd/
- VulnCheck (2026): Anthropic Glasswing November Update. https://www.vulncheck.com/blog/anthropic-glasswing-november-update
- OpenAI (2026): The Hugging Face incident and the road ahead. https://openai.com/index/hugging-face-incident-and-the-road-ahead/
- Willison, Simon (2025): The lethal trifecta for AI agents. https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
- OWASP GenAI Security Project (2025): OWASP Top 10 for Agentic Applications for 2026. https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/
- Veracode (2026): Spring 2026 GenAI Code Security Update. https://www.veracode.com/blog/spring-2026-genai-code-security/
- Weinberg, Michael (2025): Are AI Bots Knocking Cultural Heritage Offline? GLAM-E Lab. https://www.glamelab.org/products/are-ai-bots-knocking-cultural-heritage-offline/
- Aery, Sean (2025): Anubis Pilot Project Report. Duke University Libraries. https://hdl.handle.net/10161/32990
- Euronews (2026): Hot freezers, lost GPS and fake bombs: Europe's month of cyberattacks. https://www.euronews.com/2026/11/22/hot-freezers-lost-gps-and-fake-bombs-europes-month-of-cyberattacks
- British Library (2024): Learning Lessons from the Cyber-Attack. https://www.bl.uk/home/british-library-cyber-incident-review-8-march-2024.pdf
- ONCD, NSA, CISA (2026): Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf
- Cloudflare (2026): Post-quantum cryptography is still safe. https://blog.cloudflare.com/pq-is-still-safe/

**Weitere Bezüge**

- NIST (2024): First 3 Finalized Post-Quantum Encryption Standards. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards
- Europäische Kommission (2025): AI Literacy, Questions & Answers. https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers
- WKO (2026): NISG 2026. https://www.wko.at/it-sicherheit/nis2-uebersicht
- Astro: Deploy to GitHub Pages. https://docs.astro.build/en/guides/deploy/github
- Pi (Coding-Agent): https://github.com/earendil-works/pi
- DHInfra.at: https://www.dhinfra.at
- Mistral (2026): Mistral Vibe 2.0. https://mistral.ai/en/news/mistral-vibe-2-0/
- Matthew Prince zur Krypto-Warnung: https://x.com/eastdakota/status/2128329678633287903

## 10. Auftrag an Claude Code

Bewusst offen gehalten.

**Ziel.** Eine zweisprachige Unterseite für die Reihe, die bewirbt, verwaltet und Wissen teilt (Abschnitt 6.2), unter den Rahmenbedingungen aus Abschnitt 6.3.

**Vorgehen**

1. Das Repository sichten: Aufbau, Konventionen, `README.md`, `knowledge/`. Die Angaben in Abschnitt 6.1 prüfen und korrigieren.
2. Einen Vorschlag machen, wie die Unterseite und die Zweisprachigkeit am besten in das Bestehende passen. Dabei die technische Richtung aus Abschnitt 6.4 prüfen und begründet bestätigen oder ersetzen. Beide Wege skizzieren: nur die Unterseite, und die Umstellung der ganzen Seite.
3. Auf einem Branch einen Entwurf bauen, mit Platzhaltern für alles Offene.
4. Festhalten, wie die Seite gepflegt wird, in der bestehenden Dokumentation und nicht in vielen neuen Einzeldateien.

**Stand am 3.12.2026**

Schritt 1, 3 und 4 sind für einen ersten Entwurf erledigt: Das Repository ist gesichtet, die Unterseite liegt auf dem Branch `webinar-series-2027`, Aufbau und Gestaltungsgrenzen stehen in [design.md](design.md), die Pflege in der README. Von Schritt 2 ist der Weg „nur die Unterseite“ umgesetzt, die Umstellung der ganzen Seite ist nur in Abschnitt 6.4 skizziert. Die Lernziele je Thema in Abschnitt 3 sind ein Vorschlag und stehen nicht auf der Seite.

Offen für die nächste Arbeitsrunde: der Entwurf ist den beiden anderen Convenors noch nicht gezeigt, die Quellen von „Warum jetzt“ sind nicht alle im Volltext gelesen, und die Seite hat kein Vorschaubild für geteilte Links.

**Nicht tun**

- `main` verändern oder etwas veröffentlichen.
- Inhalte aus der internen Datei verwenden.
- Offene inhaltliche Fragen aus Abschnitt 8 selbst beantworten.
- Namen, Daten oder Zusagen erfinden.
