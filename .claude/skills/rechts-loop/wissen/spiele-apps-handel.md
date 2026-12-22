# Spiele, Apps, KI-Inhalte, Handel

Stand: 22.12.2026. Links = Quelle der Recherche. **[?]** unbelegt, vor Nutzung prüfen.
Plattformregeln ändern sich schneller als Gesetze: vor jeder Veröffentlichung neu öffnen.

## „Inspiriert von“ oder kopiert?

- **Frei:** Idee, Genre, Spielprinzip (Klassen, Quests, Dungeons).
- **Geschützt:** konkrete Grafik, Figuren, Texte, Musik, Code, Marken. [§ 2](https://dejure.org/gesetze/UrhG/2.html),
  [§ 23](https://dejure.org/gesetze/UrhG/23.html), [§ 69a UrhG](https://www.gesetze-im-internet.de/urhg/__69a.html),
  [§ 14 MarkenG](https://dejure.org/gesetze/MarkenG/14.html)
- **Tun:** eigene Welt, Namen, Figuren, Oberfläche, Klänge. Keine fremde Marke in Titel, Icon, Schlagwörtern, Werbung.
- **Folge:** Löschung und Kontosperre durch die Plattform, Unterlassung, Schadensersatz.

## Roblox

- **Bezahlte Zufallsgegenstände** (auch über gekaufte Spielwährung): alle Chancen in Prozent vor dem Kauf zeigen,
  gesperrte Nutzer über `PolicyService` ausschließen, keine eigene Länderliste.
  [Quelle](https://devforum.roblox.com/t/clarifying-requirements-for-paid-random-items/4654622)
- **Sichtbar für unter 16:** Altersprüfung, verifiziertes Konto, 2FA, Gebühr oder Abo, Bewertungsphase
  (100 Spieler ab 16 in 60 Tagen). [Quelle](https://create.roblox.com/docs/production/publishing/kids-and-select)
- **Auszahlung (DevEx):** ab 13 Jahren, ab 30.000 verdienten Robux, 0,0038 USD je Robux, Formular W-8.
  [Quelle](https://create.roblox.com/docs/production/monetization/developer-exchange)

## Jugendschutz und Kinder

- Altersfreigabe: Apps über den [IARC-Fragebogen](https://usk.de/fuer-unternehmen/spiele-und-apps-pruefen-lassen/spiele-und-apps-im-iarc-system/).
  Kauf, Chat und Glücksspiel-Mechanik können die Einstufung erhöhen
  ([§ 10b JuSchG](https://www.gesetze-im-internet.de/juschg/__10b.html)).
- **Lootboxen:** kein allgemeines deutsches Verbot gefunden (nur Sekundärquellen).
- 🔭 **Digital Fairness Act: nur Vorschlag (11.11.2026).** Er würde bezahlte Zufallssysteme und Pay-to-win für Minderjährige
  verbieten. [Entwurf](https://commission.europa.eu/document/download/0575d59f-554f-4a9e-b54b-e6b717175809_en?filename=Proposal+for+a+Digital+Fairness+Act.pdf)
  → Jetzt schon ohne beides planen, das spart späteren Umbau.
- **Daten:** Einwilligung erst ab 16, darunter Eltern ([Art. 8 DSGVO](https://dsgvo-gesetz.de/art-8-dsgvo/)). Am besten keine erheben.
- **Käufe Minderjähriger** brauchen Zustimmung ([§§ 107](https://dejure.org/gesetze/BGB/107.html),
  [108](https://dejure.org/gesetze/BGB/108.html), [110 BGB](https://dejure.org/gesetze/BGB/110.html)), sonst Rückabwicklung.
- **Werbung:** kein „Kauf jetzt!“ oder „Frag deine Eltern“ an Kinder
  ([UWG Anhang Nr. 28](https://www.gesetze-im-internet.de/uwg_2004/anhang.html)).

## KI und fremde Assets

- Rein per Prompt erzeugte Logos: laut [AG München, 13.02.2026](https://www.ra-plutte.de/ag-muenchen-urheberrechtsschutz-ki-content/)
  nicht geschützt (Amtsgericht, Rechtskraft unklar). Andere dürften sie also kopieren. Eigene Gestaltung dokumentieren.
- Nachgeahmte Stimmen echter Personen verletzen Persönlichkeitsrechte
  ([LG Berlin II](https://www.roedl.com/insights/kuenstliche-intelligenz-stimmen-nachahmung-verbot-synchronstimme-persoenlichkeitsrecht/)).

| Lizenz | Kommerziell? | Bedingung |
|---|---|---|
| CC0 | ja [?] | keine |
| CC BY | ja | Name, Link, Lizenz nennen |
| CC BY-NC | **nein**, auch nicht für Robux | |
| MIT / Apache | siehe `sicherheitssoftware.md` | Lizenztext mitliefern |
| GPL | ja, aber eigener Code muss bei Weitergabe auch GPL werden | in Spielen meiden |

Pro Asset festhalten: Link, Lizenz, Datum. Namensnennung ersetzt keine fehlende Lizenz.

## App-Stores

- **Trader-Status:** Wer gewerblich anbietet, dessen Anschrift und Telefon werden öffentlich.
  [Apple](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/)
  erlaubt ein Postfach. [Google](https://support.google.com/googleplay/android-developer/answer/17594752?hl=en): erklären bis 01.02.2027.
- **Google Play, neues Privatkonto:** [12 Tester, 14 Tage am Stück](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en).

## Waren verkaufen (z. B. FBA)

- **Verpackung:** LUCID-Registrierung plus Systembeteiligung, sonst [Vertriebsverbot](https://www.verpackungsregister.org/en/ppwr/system-participation-own-brands-imports).
- **Produktsicherheit:** verantwortliche Person in der EU ([VO 2023/988](https://eur-lex.europa.eu/eli/reg/2023/988/oj/eng)), bei Import meist man selbst.
- **Eigenmarke** macht einen zum Hersteller, mit allen Pflichten.
- **Elektro und Batterien:** eigene Registrierungen [vor dem Verkauf](https://www.stiftung-ear.de/anleitungen/weee-registrierung-beantragen/).
- **Import:** EORI-Nummer, kostenlos beim [Zoll](https://www.zoll.de/DE/Fachthemen/Zoelle/EORI-Nummer/Beantragung-einer-EORI-Nummer/beantragung-einer-eori-nummer_node.html).

## Was hält auf?

| Schritt | Dauer |
|---|---|
| Google-Test neues Konto | mindestens 14 Tage, danach Prüfung |
| Apple-Prüfung | 90 % unter 48 h ([Apple](https://developer.apple.com/distribute/app-review/)) |
| Roblox-Freigabe unter 16 | bis genug Spieler bewertet haben |
| Elektro-Registrierung | meist 2–4 Wochen, bei Andrang länger |
| Batterie-Registrierung | bis 1 Woche bei vollständigem Antrag |
| EORI | etwa 3–4 Tage, ältere Zoll-Angabe 3–4 Wochen |
