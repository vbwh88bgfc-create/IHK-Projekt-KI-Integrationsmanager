# Testnachweis

- **Workflow** · RSS n8n-Blog – E-Mail mit KI-Lesetipps
- **Datum** · 02.12.2026
- **Umgebung** · Manueller Testlauf in n8n mit synthetischen Eingaben und fest vorgegebenen Ausgaben der externen Knoten (Pin-Daten)

## Ergebnis

| n8n-Ausführung | Eingabe | Beobachtung |
| --- | --- | --- |
| 33 | Gemini liefert einen Lesetipp | Betreff `n8n-Blog: 2 neue Artikel mit KI-Lesetipps`. Die E-Mail enthält beide Links und den gekennzeichneten Lesetipp. `newsletterMode = ki-lesetipps`. |
| 34 | Gemini-Fehler simuliert, HTTP 429 | Betreff `n8n-Blog: 2 neue Artikel (RSS-Übersicht)`. Beide Links bleiben erhalten. Die Anbieterfehlermeldung erscheint nicht in der Nachricht. `fallbackReason = gemini-fehler`. |
| 35 | Gemini liefert nur Leerzeichen | RSS-Übersicht mit beiden Links. `fallbackReason = keine-lesetipps`. |
| 37 | Gemini liefert Text mit Abbruchgrund `MAX_TOKENS` | RSS-Übersicht mit beiden Links. Der abgeschnittene Text erscheint nicht in der Nachricht. `fallbackReason = ki-antwort-unvollstaendig`. |
| 36 | RSS-Eintrag ohne Link | Der Lauf endet nach **Artikel aufbereiten**. E-Mail-Erstellung, Versand und Protokollierung werden übersprungen. |

Alle fünf Testläufe waren erfolgreich. In den vier Läufen mit Artikeln erreichte genau eine Nachricht den simulierten Gmail-Knoten. Die Versandliste enthielt anschließend zwei Artikel. Ein dritter RSS-Eintrag mit demselben Link und einer Sprungmarke wurde nur einmal gezählt. Der Gemini-Aufruf, der E-Mail-Versand und das Schreiben der Versandtabelle wurden simuliert. Die Tests haben keine Nachrichten verschickt oder Versandzeilen erzeugt. Ein Test der echten Dienstverbindungen mit einem freigegebenen Testpostfach steht vor der Produktivfreigabe an.

## Beispieldaten zum Nachstellen

Die Beispiele verwenden absichtlich nicht aufrufbare Links. Im n8n-Editor den RSS-Auslöser und die Gemini-Ausgabe in einer Testkopie mit Pin-Daten festlegen. Gmail und den Schreibknoten der Versandtabelle mit Testausgaben belegen. Für den Versandabgleich eine leere Testtabelle auswählen.

```json
[
  {
    "title": "Testartikel B – Monitoring für Workflows",
    "link": "https://example.invalid/rss-monitoring",
    "isoDate": "2026-12-02T10:00:00Z",
    "contentSnippet": "Beispiel für die Überwachung interner Automatisierungen."
  },
  {
    "title": "Testartikel A – Ablauf für Teamaufgaben",
    "link": "https://example.invalid/rss-teamaufgaben",
    "isoDate": "2026-12-02T11:00:00Z",
    "contentSnippet": "Beispiel für einen einfachen Workflow im Team."
  },
  {
    "title": "Testduplikat",
    "link": "https://example.invalid/rss-teamaufgaben#abschnitt",
    "isoDate": "2026-12-02T09:00:00Z",
    "contentSnippet": "Identischer Artikellink mit Sprungmarke."
  }
]
```

Die Modellantwort je nach Testfall durch eines der folgenden JSON-Objekte ersetzen. Für den Negativtest im RSS-Trigger nur einen Artikel mit leerem `link` vorgeben.

| Fall | Modellantwort |
| --- | --- |
| Normalfall | `{"candidates":[{"finishReason":"STOP","content":{"parts":[{"text":"Testartikel A zeigt einen einfachen Einstieg in die Automatisierung von Teamaufgaben."}]}}]}` |
| Modellfehler | `{"error":{"message":"Simulierter Gemini-Fehler HTTP 429","statusCode":429}}` |
| Leere Antwort | `{"candidates":[{"finishReason":"STOP","content":{"parts":[{"text":"   "}]}}]}` |
| Abgebrochene Antwort | `{"candidates":[{"finishReason":"MAX_TOKENS","content":{"parts":[{"text":"Abgeschnittener Beispieltext"}]}}]}` |

## Beispielausgabe bei Modellfehler

```text
Betreff: n8n-Blog: 2 neue Artikel (RSS-Übersicht)

Neue Artikel aus dem n8n-Blog

1. Testartikel A – Ablauf für Teamaufgaben
https://example.invalid/rss-teamaufgaben

2. Testartikel B – Monitoring für Workflows
https://example.invalid/rss-monitoring

RSS-Übersicht: Die KI-Lesetipps waren für diesen Versand nicht verfügbar.
Quelle: https://blog.n8n.io/rss/
```
