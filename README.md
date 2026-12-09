# BD News Wissensbasis (Centris Markt Knowledge)

Geprüftes Marktwissen aus der Pipeline `bd-news-briefing` im **Open Knowledge Format (OKF)**:
Markdown-Dateien mit YAML-Frontmatter, versioniert in Git.

**Wichtig:** In dieses Repository schreibt ausschliesslich die App `bd-news-briefing`
(Feature 006). Bitte keine Dateien von Hand ändern – sie werden beim nächsten Schreiben
derselben Meldung überschrieben.

Aufbau (wird von der App erzeugt):

```
index.md                      Einstieg (OKF-Bundle-Metadaten, Übersicht nach Jahr, Entität, Thema)
log.md                        Änderungsprotokoll nach Datum
meldungen/<jahr>/index.md     Jahres-Index
meldungen/<jahr>/<datum>-<quelle>-<titel>.md
```

Diese README hat kein `type`-Feld und wird von OKF-Werkzeugen ignoriert.
Nur für den internen Gebrauch.
