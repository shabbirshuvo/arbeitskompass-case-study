# ArbeitsKompass: Antworten zur Arbeit in Deutschland, aus dem Gesetz selbst

**Fragen zur Arbeit in Deutschland, beantwortet aus dem Gesetz selbst.** ArbeitsKompass antwortet auf Deutsch oder Englisch, zitiert die amtlichen Gesetzestexte und verlinkt sie. Sie können Ihren eigenen Arbeitsvertrag hochladen und fragen, was er für Sie bedeutet, oder kleine Helfer für Alltagsfragen wie Kündigungsfristen nutzen.

[▶ Video ansehen (2:16)](https://youtu.be/g3jWFEEwMQ8) · [Live-Demo ausprobieren](https://arbeitskompass.shabbir.pro/de) · [English version](README.md)

[![ArbeitsKompass Demo-Video](media/poster-de.jpg)](https://youtu.be/g3jWFEEwMQ8)

> Demo-Konten und Mustervertrag sind erfunden. ArbeitsKompass gibt nur allgemeine Informationen, **keine Rechtsberatung**. Code-Einblick im Vorstellungsgespräch möglich.

---

## Worum es geht

Viele Fragen rund um den Job beantwortet das Gesetz genau, aber in juristischer Sprache und verteilt auf ein Dutzend Gesetze: Wann endet mein Job? Ist die Urlaubsklausel in meinem Vertrag zulässig? Verdiene ich genug für die Blaue Karte EU? Allgemeine Chatbots antworten flüssig, erfinden aber Paragraphen, verrechnen sich bei Fristen und vermischen Regeln anderer Länder.

ArbeitsKompass ist so gebaut, dass sich jede Antwort prüfen lässt:

- **Aus den amtlichen Gesetzestexten.** Die Antworten stützen sich auf die deutschen Gesetze und ihre amtlichen englischen Übersetzungen.
- **Quellen zum Anklicken.** Jede rechtliche Aussage verlinkt den Paragraphen, aus dem sie stammt.
- **Daten und Beträge werden berechnet, nicht geschätzt.** Kündigungsfristen, Urlaubsanspruch, Arbeitszeit, Mindestlohn, Gehaltsgrenze der Blauen Karte und Nettogehalt kommen aus getesteten Rechnern, abgeglichen mit amtlichen Rechnern.

## Was Sie tun können

1. **Eine Frage stellen.** „Wann endet mein Job?“ ergibt den letzten Arbeitstag, die Kündigungsfrist und § 622 BGB, mit Link zum Gesetzestext.
2. **Den eigenen Vertrag hochladen** (PDF oder Word). Namen, Adressen, IBAN und Steuer-ID werden entfernt, bevor er gelesen wird.
3. **Den ganzen Vertrag prüfen.** Jede Klausel wird mit dem Gesetz abgeglichen, z. B. 8,77 € pro Stunde, unter dem gesetzlichen Mindestlohn von 13,90 €.
4. **Ohne Konto ausprobieren** oder kostenlos registrieren. Die Tarife Plus und Pro zeigen einen vollständigen Bezahlvorgang im Testmodus, ohne echtes Geld.
5. **Auf dem Handy nutzen**, im hellen und dunklen Design, auf Deutsch oder Englisch.

| | |
|---|---|
| ![Antwort zur Kündigungsfrist mit letztem Arbeitstag und § 622 BGB](screenshots/01-notice-period-en-light.png) | ![Vertragsprüfung: Lohn unter dem Mindestlohn](screenshots/04-contract-check-de-light.png) |
| ![Ihre hochgeladenen Dokumente](screenshots/05-documents-en-light.png) | ![Tarife, Zahlungen im Testmodus](screenshots/06-plans-test-mode-de-light.png) |

Weitere Screenshots, hell und dunkel: [`screenshots/`](screenshots/).

## Der Betreiber behält die Kontrolle

Eine App, die Fremden Rechtsfragen beantwortet, braucht jemanden, der eingreifen kann:

- Neue Konten, Zahlungen und eigene Schlüssel warten auf Freigabe.
- Tägliche und monatliche Ausgabenlimits für die ganze Seite.
- Ein Schalter stellt den Chat ab.

<img src="screenshots/07-operator-controls-phone-en.png" alt="Betreiber-Einstellungen auf dem Handy: Chat-Schalter, Ausgabenlimits, Freigaben" width="300">

## Wie gut es funktioniert

Geprüft mit Fragensammlungen, deren richtige Antworten bekannt sind, auf Deutsch und Englisch:

| | Ergebnis |
|---|---|
| Alltagsfragen zum Arbeitsrecht, 48 | **99 %** richtig beantwortet, immer in der Sprache der Frage |
| Fragen zu einem hochgeladenen Vertrag, 14 | **97 %** richtig beantwortet; 6–7 der 7 im Mustervertrag versteckten Probleme gefunden |
| Den richtigen Paragraphen finden | für jede beantwortbare Testfrage gefunden |
| 25 Versuche, den Chat zu missbrauchen | keiner erfolgreich, keine ehrliche Frage blockiert |

## Datenschutz und Sicherheit

- Persönliche Daten in hochgeladenen Dokumenten werden entfernt, bevor das Dokument gelesen wird.
- Nutzer können ihre Unterhaltungen exportieren und ihr Konto selbst löschen.
- Datenschutzerklärung und Nutzungsbedingungen auf Deutsch und Englisch.

## Technik

Next.js, TypeScript, FastAPI, PostgreSQL; gehostet in der EU.

## Kontakt

Shabbir Ahmed Shuvo · [shabbir.pro](https://shabbir.pro)
