---
type: meldung
title: KI-Governance im Spital
description: "PwC Schweiz publizierte am 17. November 2026 einen Fachbeitrag zur KI-Governance in Spitälern mit Fokus auf Datenschutz, Patientensicherheit und Datensouveränität."
resource: "https://www.pwc.ch/de/insights/gesundheitswesen/kl-governance-im-spital.html"
tags: [ki, datenschutz, cloud_betrieb]
generated:
  by: "process:gemini-3.8-flash"
  at: "2026-12-21T07:00:06+01:00"
verified:
  by: "human:Jan Scheidegger"
  at: "2026-12-21T07:52:10+01:00"
x-bdmarkt-id: pwc-gesundheitswesen-kl-governance-im-spital
x-bdmarkt-fassung: "sha256:daf0946c120635bb16ceb8647eb0f03e67c169f720704244a4b8960ce5aed2fe"
x-bdmarkt-quelle: pwc
x-bdmarkt-datum: "2026-11-17"
x-bdmarkt-meldungsart: studie_bericht
x-bdmarkt-hauptentitaet: spitaeler
x-bdmarkt-entitaeten: [pwc]
x-bdmarkt-themenfelder: [ki, datenschutz, cloud_betrieb]
x-bdmarkt-fristen: []
x-bdmarkt-relevanz_typ: Information
x-bdmarkt-verlinkte_dokumente: []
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

# KI-Governance im Spital

**Information** · PwC Schweiz · 17.11.2026 · Studie/Bericht · [Originalmeldung](<https://www.pwc.ch/de/insights/gesundheitswesen/kl-governance-im-spital.html>)

**Hauptentität:** Spitäler · **Weitere:** PwC · **Themen:** Künstliche Intelligenz, Machine Learning, generative KI; Datenschutz, Datenbearbeitung, Einwilligungen; Hosting, Cloud, Outsourcing, IT-Betrieb

> KI-Aufbereitung (gemini-3.8-flash), von BD geprüft am 21.12.2026 durch Jan Scheidegger.

## Bedeutung für Centris

- **Produkt**: Die formulierten Governance- und Architekturprinzipien (zentrale Zugangsschicht, stufenweise Integration, Audit-Logging) lassen sich direkt als Best Practices auf eigene KI-Module und Schnittstellen übertragen.
- **Betrieb**: Bestätigt die Notwendigkeit robuster Betriebs- und Vertragsmodelle, die neben Schweizer Datenhaltung auch Lifecycle-Management, Vorfallsbehandlung und Ausstiegsszenarien transparent abdecken.
- **Risiken**: Risiko von Vertrauens- und Compliance-Verlusten, wenn KI-Lösungen ohne klare menschliche Bestätigungspunkte, Abbruchregeln und Rollenmodelle integriert werden.

## Kernaussagen

- Wirksame KI-Governance im Spital erfordert die gleichzeitige Steuerung von Datenschutz, klinischer Qualität und Betriebsverlässlichkeit.
- Ein reiner Schweizer Serverstandort genügt nicht für echte Datensouveränität; entscheidend sind vertragliche und betriebliche Regelungen zu Zugriffen, Unterauftragnehmern und Ausstiegsszenarien.
- Die Governance muss auf vier Säulen aufbauen: Recht, Daten, Betrieb und Ausstieg.
- Je nach Schutzbedarf kommen unterschiedliche Betriebsmodelle infrage: gemeinsam betriebene KI-Dienste, dedizierte Plattformen, lokaler Eigenbetrieb oder Mischformen.
- Fünf Erfolgsfaktoren für die Umsetzung sind klinische Verantwortung, verbindliche Datenwege, Use-Case-spezifische Qualität, verlässlicher Betrieb sowie Exit- und Lernprozesse.

## Betroffene

- Spitäler
- IT-Dienstleister im Gesundheitswesen
- Klinikinformationssystem-Hersteller

## Fakten und Einschätzung

**Fakten/Ausgangslage**: PwC Schweiz publizierte am 17. November 2026 einen Fachbeitrag zur KI-Governance in Spitälern mit Fokus auf Datenschutz, Patientensicherheit und Datensouveränität.

**Einschätzung**: Der Beitrag richtet sich primär an Spitäler, die beschriebenen Anforderungen an KI-Governance und Datensouveränität gelten jedoch für Schweizer Krankenversicherer und deren IT-Plattformen analog. Centris kann diese Kriterien als Leitplanken für die eigene KI-Produktentwicklung und -Positionierung nutzen.

<details>
<summary>Begründung von BD</summary>

Könnten als Idee für uns nutzen.

</details>

<details>
<summary>Originaltext</summary>

Vom Datenschutz zur Patientensicherheit und echten Datensouveränität

KI-Governance im Spital

Warum KI-Governance im Spital anders ist

Spitäler bewegen sich im Spannungsfeld von besonders schützenswerten Gesundheitsdaten, klinischen Entscheidungen und einem Betrieb, der rund um die Uhr funktionieren muss. Eine datenschutzkonforme und technisch sichere Bereitstellung von KI genügt hier nicht. Ein fehlerhaftes Ergebnis kann direkt in eine Behandlung, eine Dokumentation oder eine operative Entscheidung einfliessen; Ausfälle, unklare Zuständigkeiten oder intransparente Datenwege untergraben zugleich das Vertrauen von Patientinnen und Patienten sowie Mitarbeitenden. Wirksame KI-Governance im Spital vereint deshalb drei Ziele: den Schutz der Daten, die Qualität der klinischen Anwendung und die Verlässlichkeit des Betriebs. Sie ist kein Kontrollschritt, der erst nach der technischen Umsetzung folgt, sondern die Voraussetzung dafür, KI verantwortungsvoll in die Versorgung zu integrieren und später zu skalieren.

Vom Datenschutz zur Patientensicherheit

Datenschutz bleibt der zentrale Ausgangspunkt, markiert im Spital aber nicht das Ende der Governance. Für jeden Use Case ist zu klären, welche Aufgabe die KI übernimmt, welche Daten sie dafür wirklich benötigt, wer ihre Ergebnisse beurteilt und welche Folgen ein Fehler haben kann. Ein System, das Texte zusammenfasst, erfordert andere Kontrollen als eine Anwendung, die klinische Informationen aus Fachsystemen abruft oder Entwürfe in die Patientendokumentation zurückschreibt. Mit jedem zusätzlichen Handlungsschritt wachsen Nutzenpotenzial, Prüfbedarf und mögliche Auswirkungen. Menschliche Bestätigungspunkte, Abbruchregeln und Eskalationswege sind daher entlang des konkreten Handlungsspielraums festzulegen. Ebenso zentral ist eine klinisch relevante Qualitätssicherung: Allgemeine Benchmarks ersetzen keine Tests mit repräsentativen Aufgaben, deutscher medizinischer Fachsprache und den Dokumenten, die im Spital tatsächlich im Einsatz sind. Zu bewerten sind nicht nur Genauigkeit und Faktentreue, sondern auch Quellenbezug, Ausfallverhalten, Latenz und der erforderliche menschliche Prüfaufwand.

Der Standort allein schafft noch keine Datensouveränität

Die Verarbeitung in einem Schweizer Rechenzentrum ist ein wichtiger Baustein, beantwortet aber zentrale Fragen nicht: Wer hat administrativen Zugriff? Welche Unterauftragnehmer sind beteiligt? Werden Eingaben oder Ausgaben gespeichert? Wie werden Modelle aktualisiert, und wie werden Daten bei einem Anbieterwechsel zurückgegeben und gelöscht? Echte Datensouveränität entsteht erst aus dem gesamten Betriebs- und Vertragsmodell. Vier Perspektiven sind dabei entscheidend: Recht klärt Rechtsgrundlage, Zweck, Berufsgeheimnis und je nach Anwendung weitere regulatorische Anforderungen. Daten umfasst Minimierung, Berechtigungen, Schlüssel, Speicherung und Protokollierung. Betrieb regelt Betreiberrolle, Überwachung, Aktualisierung, Vorfälle und Wiederanlauf. Ausstieg stellt sicher, dass Daten und gegebenenfalls Modelle exportiert, gelöscht oder auf eine geprüfte Ersatzlösung überführt werden können. Erst im Zusammenspiel machen diese vier Perspektiven Kontrolle nachweisbar und verhindern, dass der Datenstandort mit Datensouveränität gleichgesetzt wird.

Abbildung 2: Vier Säulen einer kontrollierbaren KI für sensible Spitaldaten: Recht, Daten, Betrieb und Ausstieg.

Governance muss das gesamte Betriebsmodell erfassen

Je nach Schutzbedarf und zulässiger Datenverarbeitung kommen unterschiedliche Betriebsmodelle infrage: ein gemeinsam betriebener Schweizer KI-Dienst, eine dedizierte Schweizer Plattform, ein lokaler Eigenbetrieb oder ein Mischbetrieb mit Regeln je Datenklasse. Keine Variante ist per se überlegen. Ein externer Dienst bietet Tempo und elastische Nutzung, setzt aber belastbare Verträge und kontrollierte Datenwege voraus. Eine dedizierte Plattform schafft mehr Abschottung, lässt die Betriebsverantwortung jedoch weiterhin teilweise beim Anbieter. Der Eigenbetrieb gewährleistet maximale technische Kontrolle, macht das Spital aber selbst verantwortlich für Verfügbarkeit, Sicherheit, Patches, Monitoring und den Modelllebenszyklus.

Governance macht diese Unterschiede in Entscheidungen greifbar. Am Anfang steht die rote Linie: Welche Datenklassen und Zwecke sind zulässig, welche Verarbeitung darf ausserhalb des Spitals stattfinden, und wer darf auf Systeme und Protokolle zugreifen? Anschliessend werden nur die rechtlich und organisatorisch zulässigen Varianten mit demselben Aufgabenpaket getestet. Eine zentrale KI-Zugangsschicht kann Modellfreigaben, Identitäten, Budgets, Weiterleitungen und technische Protokolle steuern; die rechtliche Beurteilung und die klinische Qualitätssicherung ersetzt sie jedoch nicht. Auch die Anbindung an ein Klinikinformationssystem sollte stufenweise erfolgen: vom separaten Chat über einen begrenzten Lesezugriff und den kontrollierten Dokumentenbezug bis zum versionierten Rückschreiben mit menschlicher Bestätigung. Jede neue Integrations- oder Handlungsebene erfordert damit eine erneute Governance-Entscheidung.

Fünf Erfolgsfaktoren für die Umsetzung

Klinische Verantwortung: Jeder Use Case braucht eine fachlich verantwortliche Rolle, definierte Prüfpflichten und klare Eskalationswege.

Verbindliche Datenwege: Datenklassen, Zwecke, Berechtigungen, Verarbeitungsorte und administrative Zugriffe sind vor dem Pilot verbindlich zu klären.

Use-Case-spezifische Qualität: Modelle und Arbeitsabläufe werden mit repräsentativen Spitalaufgaben, messbaren Kriterien und dokumentierten Entscheidungsschwellen getestet.

Verlässlicher Betrieb: Monitoring, Aktualisierung, Vorfallmanagement, Wiederanlauf und Rückfalllösungen sind von Anfang an fester Bestandteil des KI-Dienstes.

Ausstieg und Lernen: Anbieterwechsel, Datenrückgabe und Löschung sind ebenso zu regeln wie die kontinuierliche Verbesserung nach dem Roll-out.

Kurz gesagt

KI-Governance im Spital wirkt, wenn sie Datenschutz, Patientensicherheit und Datensouveränität gemeinsam steuert. Der Standort der Infrastruktur zählt dabei, genügt aber nicht. Entscheidend ist, ob Datenwege, klinische Verantwortung, Betreiberrollen, Qualitätskontrollen und Ausstieg verbindlich geregelt und im Alltag nachweisbar sind. Wer diese Fragen vor der Technikwahl beantwortet und jede Erweiterung des Handlungsspielraums bewusst freigibt, legt die Grundlage dafür, dass aus einem vielversprechenden Pilotprojekt ein sicherer und dauerhaft tragfähiger KI-Dienst wird.

</details>
