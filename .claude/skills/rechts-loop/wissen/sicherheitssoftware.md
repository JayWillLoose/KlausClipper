# Sicherheitstests, Prüfdienste, Schutz-Apps, Softwareverkauf

Stand: 22.12.2026. **[S]** nur Zweitquelle oder Suchauszug · **[E]** Einordnung · **[?]** unbelegt.

## Neu und wichtig

| Datum | Was |
|---|---|
| 06.12.2025 | NIS2-Umsetzung in Kraft [S] |
| 19.06.2026 | Widerrufsbutton im Verbraucher-Shop |
| **11.09.2026** | Cyber Resilience Act: Meldepflicht gilt |
| **09.12.2026** | Neue Produkthaftung gilt, Software ist Produkt |
| 11.12.2027 | Cyber Resilience Act gilt voll (CE, SBOM, Updates) |

## Testen: was ist erlaubt?

- 🔴 Ohne Erlaubnis eine Zugangssicherung überwinden ([§ 202a StGB](https://dejure.org/gesetze/StGB/202a.html)), Daten ändern
  ([§ 303a](https://dejure.org/gesetze/StGB/303a.html)) oder Systeme erheblich stören
  ([§ 303b](https://dejure.org/gesetze/StGB/303b.html)). Schon das Vorbereiten kann strafbar sein
  ([§ 202c](https://dejure.org/gesetze/StGB/202c.html)).
- Werkzeuge mit doppeltem Zweck fallen nicht automatisch unter § 202c
  ([BVerfG 2009](https://www.bundesverfassungsgericht.de/SharedDocs/Entscheidungen/DE/2009/05/rk20090518_2bvr223307.html)). Es zählt der Einsatz.
- **Gute Absicht schützt nicht:** Die Reform für Sicherheitsforscher
  ([Entwurf 2024](https://hdr4.bmj.de/SharedDocs/Pressemitteilungen/DE/2024/1104_ComputerStrafR.html)) ist nach unserem Befund nicht in Kraft.
- **Immer vorher schriftlich:** wer erlaubt es (Berechtigter), welche Ziele, Zeitraum, Methoden, Notfallkontakt.
  Bei fremdem Hosting auch dessen Regeln prüfen [?].

| Fremde Seite ohne Auftrag | Ampel |
|---|---|
| Normal aufrufen, sichtbare Fehler und Header ansehen | 🟢 regelmäßig kein § 202a [E] |
| Logins probieren, versteckte Pfade raten, Eingaben manipulieren, Last erzeugen | 🔴 |
| Danach Werbemail „Wir haben eine Lücke gefunden“ | 🔴 Werbung ohne Einwilligung, wirkt zudem wie Druck [E] |
| Prüfung nur auf Anfrage des Betriebs | 🟢 |

## Cyber Resilience Act ([VO 2024/2847](http://publications.europa.eu/resource/celex/32024R2847))

- Gilt für gewerblich angebotene Software, auch von Einzelnen. Nicht kommerzielle Open Source ist ausgenommen.
- **Jetzt schon:** aktiv ausgenutzte Lücken und schwere Vorfälle melden, auch bei älteren Produkten: Frühwarnung 24 h,
  Meldung 72 h, dann Abschlussbericht. → Meldeweg und Kontaktadresse vor dem Verkauf festlegen.
- **Ab 11.12.2027:** CE, technische Doku, Stückliste der Bausteine (SBOM), Updates, Support in der Regel mindestens 5 Jahre.
- Ob ein reiner Online-Prüfdienst darunter fällt: offen.

## Produkthaftung ([ProdHaftG neu](https://www.recht.bund.de/bgbl/1/2026/321/regelungstext.pdf))

- Für Produkte, die ab 09.12.2026 auf den Markt kommen. Software zählt, Hersteller ist auch ein Einzelner.
- Haftung **ohne Verschulden** für Körper, privat genutzte Sachen und private Daten. Nicht per AGB ausschließbar.
- Fehlende Sicherheitsupdates können die Haftung mitbegründen.
- → Vor dem Verkauf: IT-Haftpflicht anfragen, Tests und Versionen dokumentieren, Update-Weg sicherstellen.

## Verkauf an Verbraucher

- **Updatepflicht** für den erwartbaren Zeitraum ([§ 327f BGB](https://dejure.org/gesetze/BGB/327f.html)). Dauer im Angebot nennen.
- **Download:** Widerruf erlischt nur mit ausdrücklicher Zustimmung, Kenntnisnahme und Bestätigung
  ([§ 356 Abs. 6](https://dejure.org/gesetze/BGB/356.html)). USB-Stick ist Ware, normales Widerrufsrecht [E].
- **AGB:** kein Ausschluss bei Leben, Körper, Gesundheit und grobem Verschulden ([§ 309 Nr. 7](https://dejure.org/gesetze/BGB/309.html)).

## Firmenkunden

- **NIS2:** ein Einzelner ist meist nicht direkt betroffen, Kunden geben Pflichten aber per Vertrag weiter.
  Meldefristen und Haftung vor der Unterschrift lesen.
- **Betriebsrat:** Technik, die Mitarbeiter überwachen kann, braucht Mitbestimmung ([§ 87 BetrVG](https://dejure.org/gesetze/BetrVG/87.html)).
  Protokollfunktionen abschaltbar bauen.
- **Datenschutz:** IP-Adressen und Protokolle sind regelmäßig personenbezogen. Wenig speichern, Löschfrist festlegen.
  Prüfdienst mit Zugriff auf Kundendaten braucht AV-Vertrag. Rein lokale App ohne Datenübertragung meist nicht [E].

## Werbung ([§ 5 UWG](https://dejure.org/gesetze/UWG/5.html))

- 🔴 „100 % sicher“, „unhackbar“, „DSGVO-fertig“, „rechtssicher“.
- 🟡 „erkennt 90 %“ nur mit Testmenge, Methode, Version und Datum, vorher dokumentiert.
- 🟡 Eigenes „Geprüft“-Siegel: klar sagen, wer was wann geprüft hat, darf nicht wie eine unabhängige Prüfstelle wirken [E].

## Open Source im Produkt

- **MIT/Apache:** Verkauf erlaubt, Lizenz- und Urheberhinweise mitliefern.
- **[GPL](https://www.gnu.org/licenses/gpl-faq.html):** Verkauf erlaubt, bei Weitergabe Quellcode unter GPL.
- **AGPL:** auch bei geänderter Nutzung als Online-Dienst Quellcode anbieten.
- Pro Version eine Lizenzliste erzeugen, dieselbe Liste hilft für die SBOM.

## Was hält auf?

IT-Haftpflicht, Anwaltsprüfung von AGB und Meldeweg, Markenprüfung des Namens. Früh anstoßen, laufen neben der Entwicklung.
**Vor dem Verkaufsstart einmal zum Fachanwalt für IT-Recht.**
