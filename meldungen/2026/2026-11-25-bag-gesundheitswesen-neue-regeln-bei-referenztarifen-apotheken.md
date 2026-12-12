---
type: meldung
title: "Gesundheitswesen: Neue Regeln bei Referenztarifen, Apotheken und Mutterschaftsleistungen ab 1. Januar 2027"
description: "Der Bundesrat hat am 25. November 2026 beschlossen, mehrere Massnahmen aus dem Kostendämpfungspaket 2 mit Änderungen im KVG, der KVV, dem IVG und der IVV per 1. Januar 2027 in Kraft zu setzen."
resource: "https://www.admin.ch/de/newnsb/s9YnGAWYCA0X"
tags: [tarife_abrechnung, leistungspruefung]
generated:
  by: "process:gemini-3.8-flash"
  at: "2026-12-12T14:56:23+01:00"
verified:
  by: "human:Jan Scheidegger"
  at: "2026-12-12T15:42:45+01:00"
x-bdmarkt-id: bag-s9YnGAWYCA0X
x-bdmarkt-fassung: "sha256:42ba2e0ade8b74b1fc5e6cf11ed31a75c79147ac140fcd4b904213bcca4dfa1f"
x-bdmarkt-quelle: bag
x-bdmarkt-datum: "2026-11-25"
x-bdmarkt-meldungsart: rechtsetzung
x-bdmarkt-hauptentitaet: kvg
x-bdmarkt-entitaeten: [kvv, bund-kantone]
x-bdmarkt-themenfelder: [tarife_abrechnung, leistungspruefung]
x-bdmarkt-fristen:
- datum: "2027-01-01"
  beschreibung: Inkrafttreten der KVG-, KVV-, IVG- und IVV-Änderungen (Befreiung Kostenbeteiligung Schwangerschaft ab Beginn, Abrechnung Apothekenleistungen/Impfungen via OKP, elektronische Rechnungsstellung IV)
- datum: "2029-01-01"
  beschreibung: Frist für Kantone zur Umsetzung der neuen Anforderungen an kantonale Referenztarife bei ausserkantonalen Spitalbehandlungen
x-bdmarkt-relevanz_typ: Handlungsbedarf
x-bdmarkt-verlinkte_dokumente:
- "https://www.bag.admin.ch/de/kvg-anderung-massnahmen-zur-kostendaempfung-paket-2"
- "https://www.bag.admin.ch/de/krankenversicherung-abgeschlossene-rechtsetzungsprojekte#Kostend%C3%A4mpfung-"
x-bdmarkt-ki:
  aufbereitung:
    modell: gemini-3.8-flash
    prompt_fassung: "36e7bf8adc20"
    kontext_fassung: a357d9d36ae7
  klassifizierung:
    modell: gemini-3.8-flash
    prompt_fassung: "3cf7e2d2b7dd"
    register_fassung: "2b87b6274fcb"
x-bdmarkt-ueberarbeitet_am:
---

# Gesundheitswesen: Neue Regeln bei Referenztarifen, Apotheken und Mutterschaftsleistungen ab 1. Januar 2027

**Handlungsbedarf** · Bundesamt für Gesundheit · 25.11.2026 · Rechtsetzung · [Originalmeldung](<https://www.admin.ch/de/newnsb/s9YnGAWYCA0X>)

**Hauptentität:** KVG · **Weitere:** KVV, Bund und Kantone (von BD überarbeitet) · **Themen:** Tarife und Abrechnung mit Leistungserbringern; Rechnungsprüfung, Leistungsbearbeitung, Kostengutsprachen, Rückforderungen (von BD überarbeitet)

> KI-Aufbereitung (gemini-3.8-flash), von BD geprüft am 12.12.2026 durch Jan Scheidegger.

## Bedeutung für Centris

- **Produkt**: Anpassung der Leistungsprüfung und Abrechnungsregeln in Kernsystemen wie der Swiss Health Platform (Befreiung Kostenbeteiligung ab Schwangerschaftsbeginn, Meldebefugnis für Hebammen, neue Tarifpositionen für Apothekerleistungen/Impfungen).
- **Betrieb**: Prüfregeln in E-Claim Plus müssen für die veränderten Ausnahmen von Franchise und Selbstbehalt sowie neue Leistungserbringer-Tarife per Anfang 2027 aktualisiert werden.
- **Risiken**: Terminrisiko bei der Systemumstellung per 1. Januar 2027, falls EDI-Detailtarife für Apothekenleistungen spät publiziert werden.
- **Kosten**: Einmaliger Entwicklungs- und Konfigurationsaufwand zur Anpassung der Rechnungsprüfungs- und Tarifschnittstellen.

## Kernaussagen

- Schwangere werden ab 1. Januar 2027 bereits ab Beginn der Schwangerschaft statt erst ab der 13. Woche von Franchise und Selbstbehalt befreit, und neu dürfen auch Hebammen den Beginn melden.
- Apothekerinnen und Apotheker können ab 1. Januar 2027 bestimmte Leistungen zur Medikamenteneinnahme sowie Impfungen bei Versicherten ab 16 Jahren zulasten der OKP abrechnen.
- Die Festlegung kantonaler Referenztarife für ausserkantonale Spitalbehandlungen wird einheitlich geregelt und muss spätestens ab 1. Januar 2029 am höchsten Tarif auf der kantonalen Spitalliste orientiert sein.
- In der Invalidenversicherung (IV) wird per 1. Januar 2027 die elektronische Rechnungsstellung gesetzlich verankert.

## Fristen

- 01.01.2027 – Inkrafttreten der KVG-, KVV-, IVG- und IVV-Änderungen (Befreiung Kostenbeteiligung Schwangerschaft ab Beginn, Abrechnung Apothekenleistungen/Impfungen via OKP, elektronische Rechnungsstellung IV)
- 01.01.2029 – Frist für Kantone zur Umsetzung der neuen Anforderungen an kantonale Referenztarife bei ausserkantonalen Spitalbehandlungen

## Betroffene · von BD überarbeitet

- Krankenversicherer
- Kantone
- Spitäler
- Apothekerinnen und Apotheker
- Hebammen

## Fakten und Einschätzung

**Fakten/Ausgangslage**: Der Bundesrat hat am 25. November 2026 beschlossen, mehrere Massnahmen aus dem Kostendämpfungspaket 2 mit Änderungen im KVG, der KVV, dem IVG und der IVV per 1. Januar 2027 in Kraft zu setzen.

**Einschätzung**: Die Verordnungsänderungen erfordern zwingende Anpassungen in den Tariftabellen und Abrechnungslogiken der Krankenversicherer-Kernsysteme per 2027. Für Centris bedeutet dies planbaren Umsetzungsaufwand bei Prüfregeln und Parametrisierungen im Modul Leistungsbearbeitung.

## Verlinkte Dokumente

- <https://www.bag.admin.ch/de/kvg-anderung-massnahmen-zur-kostendaempfung-paket-2>
- <https://www.bag.admin.ch/de/krankenversicherung-abgeschlossene-rechtsetzungsprojekte#Kostend%C3%A4mpfung->

<details>
<summary>Originaltext</summary>

Das Parlament hat im März 2025 im Rahmen seiner Beratungen zum Kostendämpfungspaket 2 verschiedene Massnahmen verabschiedet, die primär zum Ziel haben, bestehende Regeln im KVG zu präzisieren, Lücken beim Zugang von Patientinnen und Patienten zu Gesundheitsleistungen zu schliessen und die Versorgungskette zu stärken. An seiner Sitzung vom 25. November 2026 hat der Bundesrat entschieden, mehrere dieser Massnahmen mit den dafür nötigen Änderungen im KVG und in der KVV per 1. Januar 2027 in Kraft zu setzen.

Neue Regelung für Festlegung der Referenztarife in den Kantonen

Entscheidet sich heute eine Person für eine Behandlung in einem Spital ausserhalb ihres Wohnkantons, können ihr dadurch Mehrkosten entstehen. Denn die obligatorische Krankenpflegeversicherung (OKP) vergütet höchstens die Kosten, die gemäss kantonalem Referenztarif für die gleiche Behandlung im Wohnkanton entstanden wären. Ein zu tiefer Referenztarif kann also die freie Spitalwahl beeinträchtigen. Um den erwünschten kantonsübergreifenden Wettbewerb zwischen den Spitälern zu fördern, wird die Festlegung dieser Referenztarife durch die Kantone künftig einheitlich geregelt: Die Referenztarife für die ausserkantonale Behandlung müssen sich neu am höchsten Tarif für eine vergleichbare Behandlung in einem Spital auf der Spitalliste des Kantons orientieren. Die kantonalen Referenztarife müssen spätestens ab 1. Januar 2029 den neuen Anforderungen entsprechen.

Neue Kostenbeteiligung bei Mutterschaft

Schwangere werden neu bereits ab Beginn der Schwangerschaft für Leistungen im Krankheitsfall, Pflegeleistungen bei Krankheit, Geburtsgebrechen, Unfälle und straflosen Abbruch der Schwangerschaft von der Kostenbeteiligung (Franchise und Selbstbehalt) befreit. Bisher war das erst ab der 13. Schwangerschaftswoche der Fall. Bislang konnten zudem ausschliesslich Ärztinnen und Ärzte den Beginn einer Schwangerschaft rechtsgültig an den Krankenversicherer melden. Mit der Änderung per 1. Januar 2027 erhalten auch Hebammen diese Kompetenz.

Kostenübernahme bei Leistungen von Apothekerinnen und Apothekern

Erbringen Apothekerinnen und Apotheker bestimmte Leistungen, die die Patientinnen und Patienten bei der korrekten Einnahme und Anwendung ihrer Medikamente unterstützen, können sie diese künftig zulasten der OKP verrechnen. Welche Leistungen unter die neue Regelung fallen, legt das Eidgenössische Departement des Innern (EDI) fest. Dasselbe gilt für gewisse Leistungen der medizinischen Prävention, die Apothekerinnen und Apotheker ohne ärztliche Anordnung im Rahmen kantonal oder national organisierter Programme erbringen.

Das EDI hat bereits festgelegt, dass Apothekerinnen und Apotheker ab 1. Januar 2027 bei Versicherten ab 16 Jahren verschiedene Impfungen wie etwa die Grippeimpfung unter bestimmten Voraussetzungen zulasten der OKP durchführen können. Damit wird ein niederschwelliger Zugang zu Impfangeboten für Erwachsene geschaffen und die Rolle der Apothekerinnen und Apotheker in der Grundversorgung gestärkt.

Anpassungen bei der Invalidenversicherung

Im Rahmen des Kostendämpfungspakets 2 verabschiedeten die eidgenössischen Räte auch Anpassungen der Invalidenversicherung (IV). Neu wird die elektronische Rechnungsstellung auch in der IV gesetzlich verankert. Dies entspricht den bereits geltenden Prinzipien im Bereich der Krankenversicherung. Zudem wurde eine Anpassung bei den medizinischen Eingliederungsmassnahmen vorgenommen, die sich aus der letzten IV-Revision («Weiterentwicklung der IV», in Kraft seit dem Jahr 2022) ergeben hatte. Die entsprechenden Änderungen des Bundesgesetzes über die Invalidenversicherung (IVG) und der Verordnung über die Invalidenversicherung (IVV) treten ebenfalls per 1. Januar 2027 in Kraft.

Die Ausführungsbestimmungen zu weiteren Massnahmen, die im Rahmen des Kostendämpfungspakets 2 beschlossen wurden, befinden sich derzeit noch in der Ausarbeitung.

Weitere Informationen:

KVG-Änderung: Massnahmen zur Kostendämpfung – Paket 2

Krankenversicherung: Abgeschlossene Rechtsetzungsprojekte

</details>
