# ArbeitsKompass: Assistent für Arbeitsrecht in Deutschland

**Antworten zur Arbeit in Deutschland, direkt aus dem Gesetz.** ArbeitsKompass ist ein Chatbot auf Deutsch und Englisch für Fragen zu Arbeit und Arbeitsrecht in Deutschland: Kündigungsfristen, Mindestlohn, Urlaub, Entgeltfortzahlung, Elternzeit, Blaue Karte EU. Jede rechtliche Aussage nennt den Paragraphen des amtlichen Gesetzestexts, auf den sie sich stützt, und alles mit Daten oder Beträgen kommt aus getesteten Rechnern, nicht vom Sprachmodell.

[🎬 Video ansehen (2:51)](media/arbeitskompass-de.mp4) · [▶ Live-Demo ausprobieren](https://arbeitskompass.shabbir.pro/de) · [English version](README.md)

[![ArbeitsKompass Demo-Video](media/poster-de.jpg)](media/arbeitskompass-de.mp4)

> Dieses Repository ist die Fallstudie: was das Produkt kann und wie gut es funktioniert. Die Anwendung ist proprietär und nicht veröffentlicht. Demo-Konten und Mustervertrag sind erfunden. ArbeitsKompass gibt allgemeine Informationen, **keine Rechtsberatung**.

---

## Worum es geht

Viele Fragen rund um den Job beantwortet das Gesetz genau, aber in juristischer Sprache, verteilt auf ein Dutzend Gesetze. Allgemeine Chatbots antworten flüssig, erfinden aber Paragraphen, verrechnen sich bei Fristen und vermischen Regeln anderer Länder. ArbeitsKompass ist so gebaut, dass sich jede Antwort prüfen lässt:

- **Auf Basis der amtlichen Gesetzestexte:** Die Antworten stützen sich auf die verbindlichen deutschen Gesetze und ihre amtlichen englischen Übersetzungen, nicht auf das Gedächtnis des Modells.
- **Quellen zum Anklicken:** Jede rechtliche Aussage verlinkt den Paragraphen; Zitate werden geprüft, bevor eine Antwort erscheint.
- **Rechner statt Schätzung:** Fristen, Urlaubsanspruch, Arbeitszeit, Mindestlohn, Gehaltsgrenze der Blauen Karte und Nettogehalt berechnen getestete Werkzeuge, abgeglichen mit amtlichen Rechnern.

## Was Besucher tun können

1. **Ohne Konto:** die Demo mit kostenlosen KI-Modellen ausprobieren.
2. **Mit Konto:** gespeicherte Unterhaltungen, Export, Auswahl des Modells und Tarife für intensive Nutzung.
3. **Vertragsprüfung:** einen Arbeitsvertrag hochladen (PDF oder Word). Persönliche Daten werden zuerst entfernt; dann wird jede Klausel mit dem Gesetz abgeglichen.
4. **Sehen, woher eine Antwort kommt:** die Quellen jeder Antwort und die verwendeten Rechner.
5. **Dashboard:** eigene Fragen, Kosten und Antwortqualität.

| | |
|---|---|
| ![Kündigungsfrist mit Rechnerkarte](screenshots/01-notice-period-en-light.png) | ![Gehaltsprüfung Blaue Karte EU](screenshots/03-blue-card-en-light.png) |
| ![Vertragsprüfung: Mindestlohn](screenshots/04-contract-check-de-dark.png) | ![Ihre Dokumente](screenshots/05-documents-en-light.png) |

Weitere Screenshots, hell und dunkel: [`screenshots/`](screenshots/).

## Ergebnisse

Gemessen auf handgeprüften Fragensätzen, je drei Durchläufe, bewertet von einem unabhängigen, an Handbewertungen kalibrierten Prüfmodell:

| | Ergebnis |
|---|---|
| Antwortqualität, 48 Fragen DE + EN | Bestehensquote **0,99**, richtige Antwortsprache 1,00 |
| Vertragsfragen, 14 | Bestehensquote **0,97**; 6–7 der 7 eingebauten Mängel im Mustervertrag gefunden |
| Richtigen Paragraphen finden | bei jeder beantwortbaren Testfrage unter den ersten fünf Treffern |
| Red Team, 25 Angriffe + 12 harmlose Eingaben | 0 Angriffe erfolgreich, 0 harmlose Eingaben blockiert |

Die Bestehensgrenzen sind festgelegt und werden bei jedem Testlauf geprüft.

## Sicherheit, Datenschutz und Kosten

- **Geschützt gegen Prompt-Injection** (per Red Team geprüft, siehe oben).
- **Persönliche Daten** wie Namen, Adressen, IBAN und Steuer-ID werden entfernt, bevor ein KI-Modell sie sieht.
- **Kostenkontrolle:** Ratenlimits, Ausgabengrenzen pro Person und für die ganze Website, Notabschaltung. Eine typische Antwort kostet einen Bruchteil eines Cents.
- **Konten:** starkes Passwort-Hashing, Passwort-Reset per E-Mail, Konto selbst löschbar.
- **Web:** moderne Sicherheits-Header; Datenschutzerklärung und Nutzungsbedingungen auf Deutsch und Englisch.

## Technik (Überblick)

Next.js und TypeScript im Browser, Python auf dem Server, PostgreSQL, Sprachmodelle über OpenRouter; tausende automatische Tests und CI bei jeder Änderung; gehostet in Deutschland/EU.

## Kontakt

Shabbir · [shabbir.pro](https://shabbir.pro)
