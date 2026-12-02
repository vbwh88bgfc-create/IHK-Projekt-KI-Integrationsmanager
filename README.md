# IHK-Projekt-KI-Integrationsmanager

## 1. Kurzbeschreibung

Der n8n-Workflow **RSS n8n-Blog – E-Mail mit KI-Lesetipps** informiert ein internes IT- oder Automatisierungsteam über neue Beiträge im n8n-Blog. RSS ist ein standardisiertes Format, mit dem sich neue Beiträge automatisch abrufen lassen. Das Team erhält die Artikellinks gesammelt per E-Mail und kann im internen Chat thematisch nach Blogbeiträgen suchen.

## 2. Ziel und Nutzen

Das Team soll weniger Zeit mit der manuellen Suche und Vorauswahl verbringen. Der Newsletter bündelt neue Beiträge und liefert kurze Gründe, warum einzelne Artikel für die Praxis interessant sein könnten. Bei einer Störung des Sprachmodells bleibt die Artikelliste verfügbar. Die Versandtabelle hilft, Mehrfachmeldungen zu vermeiden.

## 3. Beschreibung der Erweiterung

Der Knoten **KI-Lesetipps mit Gemini** wiederholt einen fehlgeschlagenen Aufruf. Führt der Aufruf danach weiterhin zu einem Fehler, läuft die E-Mail-Aufbereitung mit dem Fehlerstatus weiter. **E-Mail zusammenstellen** erstellt auch bei leerer, blockierter oder abgebrochener KI-Antwort eine **RSS-Übersicht** aus den vorhandenen Titeln und Links. Diese Liste enthält die Originalverweise ohne erzeugte Lesetipps oder Fehlermeldungen des Anbieters.

Im Betreff steht dann `(RSS-Übersicht)`. In der n8n-Ausführung lassen sich der Versandmodus unter `newsletterMode` und der Grund unter `fallbackReason` ablesen. Beide Varianten verwenden denselben Gmail-Knoten und dieselbe Versandtabelle.

| Fall | `newsletterMode` | `fallbackReason` |
| --- | --- | --- |
| Lesetipps verfügbar | `ki-lesetipps` | `null` |
| Modellaufruf fehlgeschlagen | `rss-fallback` | `gemini-fehler` |
| Antwort blockiert oder unvollständig | `rss-fallback` | `ki-antwort-unvollstaendig` |
| Kein verwendbarer Text | `rss-fallback` | `keine-lesetipps` |

## 4. Ablauf des Workflows

1. **RSS abrufen.** Im aktiven Betrieb prüft **RSS-Feed ueberwachen** den öffentlichen [n8n-Blog-Feed](https://blog.n8n.io/rss/) alle 30 Minuten.
2. **Neue Artikel sammeln.** Der Workflow bereitet Titel, Link, Datum und Kurzbeschreibung auf. Er verwirft ungültige Einträge, doppelte Links im aktuellen Lauf und Artikel, die bereits in der Versandtabelle stehen. Ohne neue Artikel endet der Newsletter-Lauf.
3. **Lesetipps vorbereiten.** Der Simple Vector Store wählt anhand der inhaltlichen Ähnlichkeit bis zu drei Beiträge aus. Ohne Vektortreffer erhält Gemini die Liste der neuen Artikel zur Vorauswahl.
4. **E-Mail erstellen.** Gemini formuliert kurze Lesetipps anhand der RSS-Daten. Die E-Mail führt alle neuen Artikellinks auf und enthält entweder die als KI-Einschätzung gekennzeichneten Tipps oder den Hinweis auf die RSS-Übersicht.
5. **Intern versenden und protokollieren.** Gmail sendet die E-Mail an den fest eingestellten internen Verteiler. Erst nach erfolgreichem Versand schreibt n8n die Artikellinks und den Versandzeitpunkt in die Versandtabelle.

Die **Blogsuche im Chat** hat einen eigenen Auslöser. Sie liest denselben öffentlichen Feed und zeigt zu einer Suchanfrage bis zu drei thematisch passende Artikel mit Links an.

![Ablaufdiagramm vom RSS-Abruf über die KI-Prüfung bis zum Versand und zur Protokollierung](Ablaufdiagramm.svg)

## 5. Tools und KI-Modelle

| Tool oder Schnittstelle | Verwendung und Auswahl |
| --- | --- |
| n8n, RSS Feed Trigger und RSS Read | Die integrierten Knoten lesen den Feed und machen die Abläufe und Testergebnisse im Editor nachvollziehbar. |
| n8n Data Table | Die interne Datentabelle speichert Versanddaten. So braucht der Workflow für den Abgleich keine zusätzliche Datenbankschnittstelle. |
| Simple Vector Store und Google Gemini Embeddings (`gemini-embedding-001`) | Ein Embedding übersetzt Text in Zahlen, damit sich seine Bedeutung mit anderen Texten vergleichen lässt. Der Arbeitsspeicher genügt für den kleinen, je Lauf eingelesenen Feed-Ausschnitt. |
| Google Gemini API (`gemini-3.1-flash-lite`) | Das vorhandene Sprachmodell erstellt kurze, deutschsprachige Lesetipps aus der begrenzten Eingabe. Bei einem Fehler kann der Newsletter direkt aus den Quelldaten erstellt werden. |
| Gmail mit OAuth 2.0 | Der Gmail-Knoten versendet aus einem freigegebenen Konto. OAuth erlaubt den Zugriff über eine erteilte Berechtigung und hält das Kontopasswort aus dem Workflow heraus. |

## 6. Daten

- **Newsletter.** Der Workflow verarbeitet öffentliche Artikeltitel, Links, RSS-Kurzbeschreibungen und Veröffentlichungsdaten. Auszüge können veröffentlichte Namen enthalten. Interne Fach- oder Kundendaten sind für diesen Zweck nicht vorgesehen.
- **Chat.** Die semantische Suche verarbeitet den Suchtext über den Embedding-Dienst. Freigegeben sind allgemeine Suchbegriffe zu öffentlichen Blogthemen. Beschäftigte sollen keine Namen, Tickets, Zugangsdaten oder vertrauliche Begriffe eingeben.
- **Versand und Protokoll.** Gmail verarbeitet Absender, Zieladresse und E-Mail-Inhalt. Die Versandtabelle speichert Artikelkennung, Titel, Link und Versandzeitpunkt. Adressen können personenbezogen sein. Sie werden nicht an das Modell übergeben. Ausführungsprotokolle können Eingaben, Ausgaben und Fehlermeldungen enthalten.

## 7. Integration im Unternehmen

Technisch benötigt der Workflow eine n8n-Instanz mit den enthaltenen RSS-, Data-Table-, Gmail- und KI-Knoten, Internetzugriff auf den freigegebenen Feed und die Google-Dienste sowie ein freigegebenes Versandkonto. Der Chat ist für eine interne, zugriffsgeschützte Umgebung vorgesehen. Für Pilot und Betrieb sind getrennte Verteiler und Versandtabellen einzurichten.

| Rolle | Verantwortung |
| --- | --- |
| Fachverantwortung im IT- oder Automatisierungsteam | Genehmigt Zweck, Quelle, Verteiler und Pilot. Prüft Inhalt und Nutzen. Gibt den Produktivbetrieb und fachliche Änderungen frei. |
| n8n-Betrieb | Verwaltet Zugriffe und Zugangsdaten, überwacht Ausführungen und Modellfehler, pflegt Versionen und sichert die Versandtabelle. Bei einer Störung prüft er Versand und Tabelleneinträge vor einem erneuten Lauf. |
| Datenschutz und Informationssicherheit | Prüfen Datenflüsse, Anbieter, Aufbewahrung, Zugriffsschutz und Vorfallmeldungen vor der Freigabe und bei Änderungen. Zuständige Stellen für Lizenzen und Mitbestimmung werden bei Bedarf eingebunden. |

## 8. Governance und Compliance

| Bereich | Prüfung und Maßnahmen vor Produktivfreigabe |
| --- | --- |
| Datenschutz | Zweck, Rechtsgrundlage und Löschfristen für Adressen, Chat-Eingaben und Protokolle dokumentieren. Mit Datenschutz klären, welche Verträge zur Auftragsverarbeitung und welche Prüfung eventueller Drittlandtransfers für die eingesetzten Dienste erforderlich sind. Den Umgang mit versehentlich eingegebenen Personendaten festlegen. |
| Informationssicherheit | n8n-Projekt und Chat auf berechtigte Personen beschränken, HTTPS und ein freigegebenes Versandkonto einsetzen. Nur notwendige Berechtigungen vergeben. API-Schlüssel im n8n-Zugangsdatenbereich verwalten. |
| EU AI Act | Den Zweck als interne, redaktionelle Unterstützung im KI-Verzeichnis erfassen und anhand des tatsächlichen Einsatzes einstufen. Lesetipps als KI-Ausgabe kennzeichnen und Anwender in Quellenprüfung und Dateneingabe unterweisen. Bei einem neuen Zweck erneut bewerten. |
| Urheberrecht | Interne Zusammenfassung und Verarbeitung der RSS-Auszüge anhand von Nutzungsbedingungen und Lizenz prüfen. Im Newsletter auf den Originalbeitrag verlinken. Für eine Veröffentlichung oder einen externen Verteiler die Rechtefrage gesondert klären. |
| Mitbestimmung | Mit den zuständigen Stellen prüfen, ob der Einsatz oder die Protokollierung eine Beteiligung der Beschäftigtenvertretung erfordert. Ausführungsprotokolle für Störungsanalyse und Qualitätskontrolle verwenden. Zugriff und Zweck verbindlich festlegen. |
| Interne Richtlinien | KI-, Cloud- und E-Mail-Freigaben dokumentieren. Für Quelle, Modell, Empfängerkreis und Änderung der Aufbewahrung eine verantwortliche Person und einen Freigabeweg festlegen. |

## 9. Risiken und Gegenmaßnahmen

| Risiko | Gegenmaßnahme |
| --- | --- |
| Gemini fällt aus oder antwortet unvollständig | Begrenzte Wiederholungen und RSS-Übersicht aus der Quelle. Der Betrieb prüft den Grund im Ausführungsprotokoll und untersucht wiederholte Fallbacks. |
| Falsche oder manipulierte Lesetipps | Gemini bekommt RSS-Daten als Quellenmaterial. Der Newsletter kennzeichnet KI-Text und verlinkt auf die Originalbeiträge. Das Team prüft Stichproben und verifiziert technische Empfehlungen vor der Anwendung. |
| Datenabfluss über Chat oder falschen Verteiler | Interner Chat-Zugang, Hinweise zu erlaubten Suchbegriffen, geschützte Zugangsdaten und feste, geprüfte Empfängeradresse. |
| Doppelversand nach einem Fehler beim Protokollieren | Vor dem Versand nach der Artikelkennung suchen und nach erfolgreichem Versand protokollieren. Bei unklarem Status zuerst das Versandpostfach und die Tabelle abgleichen. Nur eine produktive Instanz für denselben Verteiler betreiben. |
| RSS- oder Gmail-Ausfall, abgelaufene Berechtigung | Fehlgeschlagene Läufe im Auftrag des Betriebs überwachen, Berechtigungen regelmäßig prüfen und Fehler vor einem erneuten Start abgleichen. Die RSS-Übersicht setzt erreichbare RSS-Daten und funktionierenden E-Mail-Versand voraus. |

## 10. Menschliche Kontrolle

Die Fachverantwortung prüft Beispielmails gegen die Originalartikel und gibt Inhalt, Quelle, Verteiler und Chat-Zugriff vor dem Start frei. Veröffentlichungen, Weiterleitungen an externe Empfänger und Änderungen an Quelle oder Modell brauchen eine neue Freigabe. Für den laufenden Versand an den freigegebenen internen Verteiler genügt eine redaktionelle Stichprobe. Technische Empfehlungen werden vor ihrer Umsetzung fachlich geprüft. Meldet das Team eine fehlerhafte Empfehlung, prüft die Fachverantwortung den Originalartikel und der Betrieb setzt den Versand bei Bedarf aus.

## 11. Test und Erfolgsmessung

Fünf n8n-Testläufe am 02.12.2026 haben den Normalfall, den simulierten Modellfehler, eine leere Antwort, eine abgebrochene Antwort und einen ungültigen Feed-Eintrag abgedeckt. In den drei Ersatzfällen ergab sich dieselbe RSS-Übersicht mit zwei Artikeln und jeweils dem passenden Grund. Gemini-Antwort, Gmail-Versand und das Schreiben der Versandtabelle waren simuliert. Die Aufbereitung, Verzweigung und Aufteilung der Versandliste liefen in n8n. Testdaten, Ausführungen und Beispielausgaben stehen im [Testnachweis](TESTNACHWEIS.md).

Für den Pilot vergleicht das Team die wöchentliche Zeit für Sichtung und Auswahl mit dem bisherigen manuellen Aufwand. Vorgeschlagene Abnahmekriterien sind mindestens 15 Minuten Ersparnis pro Woche, keine beobachteten Doppelmeldungen im Pilot und vollständige Titellisten bei Modellfehlern. Der Betrieb erfasst die Anzahl versendeter Newsletter und der Ersatzläufe. Bei gehäuften Ersatzläufen prüft er Modell, Zugangsdaten und Kontingent. Die wirtschaftliche Wirkung wird erst im Pilot gemessen.

## 12. Installation und Nutzung

1. **Workflow importieren.** In n8n [RSS-Newsletter.n8n.json](RSS-Newsletter.n8n.json) importieren. Den Workflow für die Einrichtung deaktiviert lassen.
2. **Versandtabelle einrichten.** Die n8n Data Table `RSS_n8n_versendete_Artikel` anlegen. `articleKey`, `title` und `link` erhalten den Typ **String**, `sentAt` den Typ **Date**. In **Bereits versendete Artikel ausschliessen** und **Versendete Artikel merken** dieselbe Tabelle auswählen.
3. **Zugangsdaten zuordnen.** In **KI-Lesetipps mit Gemini** und beiden **Gemini Embeddings**-Knoten die freigegebene Gemini-Verbindung auswählen. In **E-Mail mit Gmail senden** das Gmail-OAuth-Konto und zunächst ein internes Testpostfach eintragen. Schlüssel und Passwörter gehören ausschließlich in die dafür vorgesehene Zugangsdatenverwaltung.
4. **Feed und Test prüfen.** Die Feed-URL `https://blog.n8n.io/rss/` in beiden RSS-Knoten kontrollieren. Die Fälle aus dem [Testnachweis](TESTNACHWEIS.md) in einer Testkopie nachstellen. Anschließend den normalen Ablauf mit aktiven Dienstverbindungen gegen ein freigegebenes Testpostfach und eine leere Testtabelle prüfen. Im Ausführungsverlauf die Artikelliste, `newsletterMode` und die Tabellenzeilen überprüfen.
5. **Freigeben und aktivieren.** Nach der Prüfung temporäre Testdaten entfernen, den freigegebenen Verteiler und die produktive Tabelle wählen, den internen Chat-Zugriff überprüfen und den Workflow veröffentlichen. Die ersten produktiven Ausführungen durch den Betrieb kontrollieren.
