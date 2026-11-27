# Architekturdiagramme \+ Dokumentationen Walking Skeletons

Version: 2

Datum: 02.11.2026, 08.11.2026

**Inhalt**

# Fertige Architektur


<https://student-team-j5t5civk.atlassian.net/wiki/spaces/TD/whiteboard/50135041>


## Speech-to-Speech-Lösung

### S2S Recherche:

Die Anleitung von OpenAI für Echtzeitübersetzung. Sie erklärt, wie sich Übersetzungs-Sessions von Voice-Agent-Sessions unterscheiden. Außerdem enthält sie WebRTC- und WebSocket-Beispiele (PCM16, 24 kHz). Wichtig ist der kurze Einblick in den Aufbau einer WebSocket-Verbindung für das OpenAI-Modell:  <https://developers.openai.com/api/docs/guides/realtime-translation#close-a-websocket-session>

Ein Demo-Projekt für einseitige Live-Übersetzung. Eine Speaker-App öffnet pro Zielsprache eine eigene Realtime-Session. Die übersetzten Audiostreams werden über einen Socket.IO-Server an eine Listener-App gespiegelt. Benutzt WebRTC, also nicht so relevant.  empfohlen:[https://github.com/openai/openaicookbook/blob/main/examples/voice\_solutions/one\_way\_translation\_using\_realtime\_api.mdx](https://github.com/openai/openai-cookbook/blob/main/examples/voice_solutions/one_way_translation_using_realtime_api.mdx) 


GPT-Realtime-2 API Tutorial (12. Mai 2026) zeigt drei Python-WebSocket-Tests: Transkription (gpt-realtime-whisper), Übersetzung (gpt-realtime-translate) und Voice-Assistent (gpt-realtime-2) mit Barge-In. Das Repo hierzu hat wichtigen Code für die S2S Pipeline: <https://www.datacamp.com/tutorial/gpt-realtime-2-api> und das Repo: [https://github.com/KhalidAbdelaty/gpt-realtime-api/blob/main/test2\_translation.py](https://github.com/KhalidAbdelaty/gpt-realtime-api/blob/main/test2_translation.py)


Eine Web-App für Live-Übersetzung und -Transkription bei Meetings, gebaut auf Azure Foundry und auf Databricks Apps deploybar. Ein FastAPI-Backend proxyt die WebSocket-Session. Gutes Beispiel für Websockets: <https://github.com/nakazax/realtime-translator>


Papers für Benchmarks. Wichtig hier sind die Diagramme für die Benchmark-Architekturen. 

<https://arxiv.org/pdf/2605.30792>

<https://ar5iv.labs.arxiv.org/html/2607.17544> 


### S2S Diagramm:

<https://student-team-j5t5civk.atlassian.net/wiki/spaces/TD/whiteboard/41549842>

|  |  |
| --- | --- |
| **benchmark.py – Benchmark API** | Ist der Einstieg für Benchmark-Aufrufe aus dem Frontend. Die API nimmt die gewählten Einstellungen entgegen, beispielsweise Kandidaten und Testfälle, und startet damit den Runner. Wie ein Controller. |
| **Command Line** | Ermöglicht den Start über einen Befehl im Terminal. Die benötigten Einstellungen werden als Argumente übergeben.  |
| **runner.py – Benchmark-Steuerung** | Koordiniert die Benchmark. Er erhält die über Frontend oder Kommandozeile gewählte Konfiguration und führt die Testfälle mit den ausgewählten Kandidaten aus. Dafür verwendet er die gemeinsame Schnittstelle. Anschließend sammelt er die erzeugten Übersetzungen und Messdaten, übergibt sie an die Auswertung und veranlasst die Speicherung der Ergebnisse.Im Frontend wählt man z.B.: Kandidaten: OpenAI und eine weitere Lösung, Testset: zehn deutsche Audioaufnahmen, Zielsprache: Englisch.Dann entstehen 20 einzelne Ausführungen: Jeder Kandidat verarbeitet jede Audioaufnahme einmal.Der Runner ruft für jede Kombination aus Testfall und Kandidat die gemeinsame Methode auf. |
| **Interface.py – Kandidaten-Schnittstelle** | Legt fest, wie der Runner mit einem Kandidaten kommuniziert: Welche Eingaben erhält der Kandidat, wie wird er aufgerufen und welche Daten muss er zurückgeben? Beispiel: Das Interface legt fest, dass jeder Kandidat eine Methode run(testfall) haben soll. c\_openai.py enthält die OpenAI-Umsetzung dieser Methode. Der Runner führt dann den Kandidaten.run(testfall) aus. |
| **registry.py** | Der Runner bekommt also die Kandidaten-**Auswahl** über den API-Aufruf. Die Registry sagt ihm, **welche Implementierung zu dieser Auswahl gehört**. Also gehört die Auswahl OpenAI zu der Implementierung c\_openai und I\_openai.py. **Zwingend nötig ist eine eigene registry.py dafür nicht.** Der Runner könnte die Zuordnung auch selbst enthalten. Die Registry ist eine Möglichkeit, diese Zuordnungen an einer zentralen Stelle zu sammeln – besonders hilfreich, wenn weitere Kandidaten dazukommen.  |
| **c\_openai.py – OpenAI-Kandidat** | Implementiert die gemeinsame Schnittstelle für eine auf OpenAI basierende Lösung. Der Kandidat bereitet die Testeingaben vor, verwendet die benötigte Provider-Integration (i\_openai.py) und überführt die Antwort in das gemeinsame Ergebnisformat. Z.B. macht er Resampling von Audioformaten von 16 KHZ auf 42. |
| **Provider-Integration, z. B. i\_openai.py** | Die WebSocket-Verbindung zu einem Kandidaten, beinhaltet Authentifizierung, Aufbau und Versand der Anfrage sowie Verarbeitung der Antwort. |
| **Auswertung ** | Bewertet die Ausgaben der Kandidaten und berechnet Kennzahlen aus den gesammelten Messdaten. Zum Beispiel ein Vergleich des Originaltranskripts mit dem Output-Transkript für Übersetzungsqualität. Hier könnte auch später der Gesamtscore berechnet werden |
| **result\_repository.py** | Übernimmt die Speicherung der Ergebnisse.Es ist die Verbindung zur Datenbank: Statt dass der Runner selbst Datenbankzugriffe ausführt, übergibt er die Ergebnisse an das Repository.  |
| **model.py – Gemeinsame Datenmodelle** | Die Ergebnisse werden zunächst in eine gemeinsame Datenstruktur gebracht und anschließend gespeichert.  |

### S2S Dokumentation für das Walking Skeleton:

Das Walking Skeleton ist noch nicht so groß wie dieses Diagramm. Momentan funktioniert es mit **Command Line → i\_openai.py Skript → OpenAI →  i\_openai.py Skript  → Dateien und Terminalausgabe.**

Benchmark start von der Command Line:

*python "backend\\app\\integrations\\i\_openai.py" "testdata\\de\_Kunde\_001\_test-mono-24k.wav" --target en --output translated.wav*


Der Output ist momentan auch nur eine kurze JSON-Datei mit der Übersetzung und dem dazugehörigen Audio: 

```json
{
  "input_file": "testdata\\de_Kunde_001_test-mono-24k.wav",
  "target_language": "en",
  "source_transcript": 
  " Guten Tag, äh ich habe eine Frage zu meinem Vertrag. Meine Vertragsnummer ist      vier acht zwei sieben drei neun eins. Und ich möchte wissen, ob meine Rechnung      über ähm 129 Euro 50 äh bereits bezahlt wurde",
  "translated_transcript": 
  "Good day, I have a question about my contract. My contract number is4827391. And    I'd like to knowwhether my bill of 128.50has already been paid."
}
```


## Kaskadierende-Lösung – Multi-Provider-Kaskade

### Kaskade Recherche: 


**Deepgram – Speech-to-Text mit vorab aufgezeichneten Audiodateien**

Die offizielle Deepgram-Dokumentation erklärt, wie lokale Audiodateien über die Speech-to-Text-API transkribiert werden. Sie enthält Beispiele für HTTP-Anfragen, die Verwendung von Nova-3 und die Verarbeitung der JSON-Antwort mit dem erkannten Transkript. Besonders relevant ist das Beispiel zum Hochladen einer lokalen WAV-Datei, da der aktuelle Walking Skeleton ebenfalls eine WAV-Testdatei an Deepgram übergibt.

<https://developers.deepgram.com/docs/pre-recorded-audio> 

**DeepL – Python-Bibliothek für die Textübersetzung**

Das offizielle GitHub-Repository von DeepL erklärt die Einbindung der DeepL Translation API in Python. Es zeigt die Einrichtung eines `DeepLClient`, die Authentifizierung über einen API-Schlüssel und die Verwendung von `translate_text()` mit Ausgangs- und Zielsprache. Diese Beispiele sind für die implementierte Übersetzungsintegration `i_deepl.py` relevant, welche das deutsche Transkript ins Englische übersetzt.

<https://github.com/DeepL/deepl-python> 

**ElevenLabs – Text-to-Speech API**

Die offizielle API-Referenz von ElevenLabs beschreibt, wie Text über den Endpunkt `/v1/text-to-speech/{voice_id}` in Sprache umgewandelt wird. Sie dokumentiert unter anderem die Authentifizierung, die Übergabe des Textes, die Auswahl des Sprachmodells über `model_id` und die Rückgabe der Audiodaten. Das ist für `i_elevenlabs.py` relevant, da dort aus der englischen Übersetzung eine MP3-Audiodatei erzeugt wird.

<https://elevenlabs.io/docs/api-reference/text-to-speech/convert> 

**ElevenLabs – Auswahl eines geeigneten TTS-Modells**

Die Modellübersicht von ElevenLabs beschreibt die Unterschiede zwischen den verfügbaren Sprachsynthesemodellen hinsichtlich Sprachunterstützung, Qualität und Latenz. Besonders relevant ist Eleven Flash v2.5, das für Anwendungen mit geringer Verzögerung vorgesehen ist. Im aktuellen Walking Skeleton wird dieses Modell zur Erzeugung der englischen Sprachausgabe verwendet.

<https://elevenlabs.io/docs/overview/capabilities/text-to-speech> 

### Recherche zur Weiterentwicklung der Kaskade:

**Deepgram – Streaming Speech-to-Text über WebSocket**

Die offizielle Deepgram-API-Referenz erklärt die Echtzeittranskription über eine WebSocket-Verbindung. Audiodaten können fortlaufend übertragen und Transkriptionsergebnisse während der Verarbeitung empfangen werden. Die Dokumentation beschreibt außerdem Nachrichten zum Abschließen oder Beenden eines Audiostreams. Diese Schnittstelle ist für die geplante Erweiterung relevant, bei der WAV-Testdateien nicht mehr vollständig, sondern in Audio-Chunks übertragen werden sollen.

<https://developers.deepgram.com/reference/speech-to-text/listen-streaming> 

**ElevenLabs – Echtzeit-Sprachgenerierung über WebSocket**

Die ElevenLabs-Dokumentation erklärt, wie Text und generierte Audiodaten über eine länger bestehende WebSocket-Verbindung verarbeitet werden können. Sie enthält Informationen zum WebSocket-Endpunkt für Text-to-Speech und zur fortlaufenden Audiogenerierung. Diese Anleitung ist für die spätere Streaming-Kaskade relevant, damit übersetzter Text schrittweise vertont werden kann, ohne auf den vollständigen Text warten zu müssen.

<https://elevenlabs.io/docs/eleven-api/guides/how-to/websockets/realtime-tts> 

**ElevenLabs – Latenzoptimierung bei Text-to-Speech**

Diese Dokumentation beschreibt verschiedene Möglichkeiten zur Verringerung der Verzögerung bei der Sprachgenerierung. Dazu gehören die Auswahl latenzoptimierter Modelle, Streaming, WebSockets und der Einfluss der verwendeten Stimme. Sie ist für den späteren Benchmark interessant, insbesondere für die Untersuchung von Time to First Audio und die Optimierung der Audioausgabe.

<https://elevenlabs.io/docs/eleven-api/guides/how-to/best-practices/latency-optimization> 


### Kaskade Diagramm: 

<https://student-team-j5t5civk.atlassian.net/wiki/spaces/TD/whiteboard/41746435?atl_f=PAGETREE>

### Beschreibung des Architekturdiagramms

Das Architekturdiagramm stellt sowohl eine **mögliche gemeinsame Benchmark-Zielarchitektur** als auch die **bereits implementierte Multi-Provider-Kaskade** dar.

Der linke Bereich zeigt die geplante Einbindung von Speech-to-Speech- und Kaskadenlösungen in einen gemeinsamen Benchmark. Der rechte Bereich zeigt die aktuelle Implementierung der Kaskade mit Deepgram, DeepL und ElevenLabs.

Die blau markierte Verbindung stellt die geplante Anbindung der bestehenden Kaskadenlogik über einen eigenständigen Cascade Candidate an den gemeinsamen Benchmark dar.

### Mögliche Zielarchitektur (geplant)

Die geplante Architektur sieht einen gemeinsamen Benchmark Runner vor, über den unterschiedliche Übersetzungslösungen einheitlich ausgeführt und miteinander verglichen werden können.

Dabei sollen sowohl **Speech-to-Speech-Lösungen (S2S)** als auch **kaskadierende Lösungen (STT → MT → TTS)** als eigenständige Candidates eingebunden werden.

Der gemeinsame Benchmark Runner soll die ausgewählten Candidates starten, deren Ergebnisse entgegennehmen und eine einheitliche Auswertung ermöglichen.

Eine gemeinsame Candidate-Schnittstelle soll festlegen, welche Eingaben die Candidates erhalten, wie sie aufgerufen werden und welche Daten sie zurückgeben müssen.

Für die Kaskade ist ein eigener **Cascade Candidate** vorgesehen, der die bereits vorhandene Kaskadenlogik kapselt und sie über die gemeinsame Schnittstelle für den Benchmark bereitstellt.

Gemeinsame Ergebnisstrukturen und Metriken sollen sicherstellen, dass unterschiedliche Übersetzungsarchitekturen anhand einheitlicher Kriterien bewertet und verglichen werden können.

Diese Zielarchitektur ist ein konzeptioneller Vorschlag. Insbesondere die gemeinsame Candidate-Schnittstelle, die Ergebnisstrukturen und die Anbindung der vollständigen Kaskade müssen noch im Team abgestimmt und implementiert werden.

### Geplante Komponenten und Verantwortlichkeiten

| Komponente | Geplante Verantwortung |
| --- | --- |
| **Command Line / Benchmark API** | Ermöglicht den einheitlichen Start von Benchmarks über die Kommandozeile oder eine API. Die gewählte Konfiguration, beispielsweise Candidate und Testdatei, wird an den gemeinsamen Runner übergeben. |
| **Gemeinsamer Benchmark Runner** | Koordiniert die Benchmark-Durchläufe, startet die ausgewählten S2S- oder Cascade-Candidates und sammelt deren Ergebnisse. Er soll unabhängig von der internen Architektur der jeweiligen Übersetzungslösung arbeiten. |
| **Gemeinsame Candidate-Schnittstelle** | Definiert einen einheitlichen Vertrag für die Candidates. Dazu gehören die benötigten Eingaben, der Aufruf und die zurückzugebenden Ergebnisse. |
| **S2S Candidate** | Kapselt eine Speech-to-Speech-Lösung, beispielsweise auf Basis der OpenAI Realtime API, und stellt ihre Ergebnisse im gemeinsamen Format bereit. |
| **Cascade Candidate** | Kapselt die vollständige Kaskade aus Spracherkennung, Textübersetzung und Sprachsynthese. Er soll die bestehende Kaskadenlogik verwenden und deren Ergebnisse an den gemeinsamen Benchmark Runner zurückgeben. |
| **Gemeinsame Ergebnisstrukturen und Metriken** | Legen fest, welche Ergebnisdaten und Kennzahlen einheitlich erfasst werden. Dazu können Transkripte, Übersetzungen, Audiodateien, Modellinformationen und Latenzen gehören. |
| **Auswertung und Speicherung** | Wertet die Ergebnisse der unterschiedlichen Candidates anhand gemeinsamer Kriterien aus und speichert sie für spätere Vergleiche. |

### Aktuelle Implementierung – Multi-Provider Cascade Walking Skeleton

Der rechte Bereich des Architekturdiagramms zeigt die bereits implementierte Multi-Provider-Kaskade mit ihren wichtigsten Python-Komponenten.

Dargestellt sind der zentrale Cascade Benchmark Runner, die Provider-Integrationen, die vorhandenen Schnittstellen und Datenmodelle sowie die Ergebnisspeicherung.

Die Aufgaben der einzelnen Komponenten werden in der folgenden Tabelle erläutert. Der konkrete Ausführungsablauf wird im Abschnitt „Kaskade Dokumentation Walking Skeleton“ beschrieben.

### Bereits implementierte Komponenten und Verantwortlichkeiten

| Datei / Komponente | Verantwortung |
| --- | --- |
| **Command Line** | Ermöglicht den Start des Cascade Benchmarks über einen Terminalbefehl. Dabei werden der Pfad zur WAV-Testdatei und die Provider-Parameter an den Runner übergeben. |
| `run_cascade.py`** – Cascade Benchmark Runner** | Ist die zentrale Steuerung der Kaskade. Er verarbeitet die übergebenen Parameter, führt die drei Verarbeitungsschritte nacheinander aus, übernimmt die Rückgabewerte und misst die jeweiligen Verarbeitungszeiten. Anschließend bereitet er die Benchmark-Ergebnisse auf und speichert die Ergebnisdateien. |
| `c_deepgram.py`** – STT Candidate** | Bindet Deepgram Nova-3 als Speech-to-Text-Kandidaten in die Benchmark-Struktur ein. Er verwendet die Deepgram-Integration zur Spracherkennung und stellt das Transkriptionsergebnis für die weitere Verarbeitung bereit. |
| `i_deepgram.py`** – Deepgram Integration** | Kapselt die technische Kommunikation mit der Deepgram-API. Sie übernimmt den API-Aufruf mit der Audiodatei und verarbeitet die Antwort, aus der das erkannte Transkript entnommen wird. |
| `i_deepl.py`** – Translation Integration** | Übernimmt die Textübersetzung über die DeepL Translation API. Sie erhält das deutsche Transkript, übergibt es an DeepL und liefert die englische Übersetzung zurück. |
| `i_elevenlabs.py`** – TTS Integration** | Übernimmt die Sprachsynthese über die ElevenLabs API. Sie verarbeitet den englischen Text und erzeugt daraus die englische Audioausgabe. |
| `core/interfaces.py`**– Schnittstellen** | Definiert Schnittstellen für STT-, Translation- und TTS-Kandidaten. Sie legen die grundlegenden Anforderungen an die jeweiligen Kandidaten fest und bilden eine Grundlage für spätere Erweiterungen. |
| `core/models.py`** – Ergebnisstrukturen** | Definiert mit `StageResult` und `BenchmarkResult` die Datenstrukturen zur Erfassung einzelner Verarbeitungsschritte und des gesamten Benchmark-Durchlaufs. |
| `results/cascade/`** – Ergebnisspeicherung** | Enthält die gespeicherten Benchmark-Ergebnisse als JSON sowie die erzeugte MP3-Datei und optional eine konvertierte WAV-Datei. |

**Hinweis zur Architektur:** Die vorhandenen Schnittstellen in `core/interfaces.py` beschreiben einzelne Verarbeitungsschritte. Sie sind nicht automatisch mit der geplanten gemeinsamen Schnittstelle für vollständige S2S- und Cascade-Candidates gleichzusetzen.

**Hinweis zum Datenfluss:** Die Verbindungen im Diagramm veranschaulichen die Verarbeitungsschritte und deren Ein- und Ausgaben. Technisch erfolgt die Steuerung zentral über `run_cascade.py`. Die Provider-Integrationen kommunizieren jeweils mit ihren externen Diensten und rufen sich nicht gegenseitig auf.

---

## Kaskade Dokumentation Walking Skeleton

### Ziel

Ziel des Walking Skeleton ist die Implementierung einer funktionsfähigen **Multi-Provider-Kaskade zur Sprachübersetzung**.

Dafür werden drei unterschiedliche Anbieter miteinander kombiniert:

- **Deepgram Nova-3:** Speech-to-Text (STT)
- **DeepL Translation API:** Machine Translation (MT)
- **ElevenLabs Flash v2.5:** Text-to-Speech (TTS)

Die Kaskade verarbeitet eine vorab aufgezeichnete deutsche WAV-Datei und erzeugt daraus eine englische Sprachausgabe.

Der Walking Skeleton dient als technischer Nachweis, dass die drei Anbieter zu einer vollständigen Übersetzungskette verbunden werden können.

### Ausführungsablauf

1. **Benchmark starten**

Der Benchmark wird über die Command Line gestartet.

Dabei werden der Pfad zur WAV-Testdatei sowie die Provider-Parameter an `run_cascade.py` übergeben.

1. **Speech-to-Text (STT)**

Der Cascade Benchmark Runner ruft den Deepgram-STT-Kandidaten (`c_deepgram.py`) auf.

Dieser verwendet die Deepgram-Integration (`i_deepgram.py`), um die Audiodatei an die Deepgram-API zu übergeben.

Deepgram Nova-3 transkribiert die deutsche Sprache. Das erkannte Transkript wird an den Runner zurückgegeben.

Zusätzlich wird die Dauer des STT-Verarbeitungsschritts erfasst.

1. **Machine Translation (MT)**

Der Runner übergibt das erkannte deutsche Transkript an die Übersetzungsintegration `i_deepl.py`.

Diese verwendet die DeepL Translation API, um den Text ins Englische zu übersetzen.

Die englische Übersetzung wird an den Runner zurückgegeben und für den nächsten Verarbeitungsschritt verwendet.

Auch die Verarbeitungszeit der Übersetzung wird gemessen.

1. **Text-to-Speech (TTS)**

Der Runner übergibt die englische Übersetzung an `i_elevenlabs.py`.

Die Integration verwendet die ElevenLabs API mit dem Modell Eleven Flash v2.5, um aus dem englischen Text gesprochene Sprache zu erzeugen.

Das generierte Audio wird als MP3-Datei gespeichert. Zusätzlich wird die TTS-Verarbeitungszeit erfasst.

1. **Benchmark-Ergebnis**

Nach Abschluss aller drei Verarbeitungsschritte sammelt der Runner die Transkripte, Modellinformationen und Zeitmessungen.

Die Ergebnisse werden mithilfe der vorhandenen Datenstrukturen aus `core/models.py` strukturiert erfasst.

Anschließend werden die Dateien unter `results/cascade/` gespeichert:

- `ergebnis.json` – Modellinformationen, Transkripte und Zeitmessungen
- `uebersetzung.mp3` – generierte englische Sprachausgabe
- `uebersetzung.wav` – optional konvertierte WAV-Datei

### Technischer Aufbau

Die Implementierung trennt die zentrale Steuerung, die Candidate-Anbindung, die Provider-Integrationen und die Ergebnisstrukturen voneinander.

Für Deepgram existiert bereits eine eigene STT-Candidate-Klasse (`c_deepgram.py`), die die Deepgram-Integration verwendet. DeepL und ElevenLabs werden dagegen aktuell direkt über ihre Integrationsfunktionen vom Cascade Runner aufgerufen.

`core/interfaces.py` definiert die Schnittstellen für STT-, Translation- und TTS-Kandidaten. `core/models.py` stellt mit `StageResult` und `BenchmarkResult` die Datenstrukturen für die Verarbeitungsergebnisse bereit.

Durch diese Trennung können zukünftig weitere Anbieter und Kandidaten ergänzt werden.

**Abgrenzung zur geplanten gemeinsamen Architektur**

Der aktuelle `run_cascade.py` steuert ausschließlich die Kaskade und ist noch kein gemeinsamer Benchmark Runner für S2S- und Kaskadenlösungen.

Geplant ist, die bestehende Kaskade über einen eigenständigen Cascade Candidate in den gemeinsamen Benchmark einzubinden. Dafür sollen eine gemeinsame Candidate-Schnittstelle und einheitliche Ergebnisstrukturen verwendet werden.

Die konkrete Umsetzung muss noch im Team abgestimmt werden.

### Ausführung

Der Walking Skeleton kann über die Command Line mit folgendem Befehl gestartet werden:

```
python -m backend.app.benchmark.run_cascade testdata/de_Kunde_001_test.wav --stt deepgram --translation deepl --tts elevenlabs
```

Für die Ausführung müssen die benötigten API-Zugangsdaten als Umgebungsvariablen gesetzt sein.

### Erfolgreicher Testlauf

Die Multi-Provider-Kaskade wurde erfolgreich mit einer deutschen WAV-Testdatei ausgeführt.

Dabei wurde die deutsche Sprachaufnahme mit Deepgram Nova-3 transkribiert, das erkannte Transkript mit DeepL ins Englische übersetzt und anschließend mit ElevenLabs Flash v2.5 eine englische Audioausgabe erzeugt.

**Gemessene Verarbeitungszeiten:**

| Verarbeitungsschritt | Gemessene Latenz |
| --- | --- |
| Deepgram Nova-3 – STT | 3,159 s |
| DeepL – Translation | 0,574 s |
| ElevenLabs Flash v2.5 – TTS | 1,628 s |
| **Gesamtdauer des Ablaufs** | **5,421 s** |

Die Gesamtdauer umfasst den Ablauf einschließlich zusätzlichen Overheads außerhalb der drei einzeln gemessenen Verarbeitungsschritte.

Die erzeugten Transkripte, Modellinformationen und Zeitmessungen wurden als JSON-Datei gespeichert. Zusätzlich wurden die englische MP3-Ausgabe und eine konvertierte WAV-Datei erzeugt.

Der erfolgreiche Test bestätigt, dass die drei Provider technisch miteinander verbunden wurden und die dateibasierte Übersetzungskette vollständig durchlaufen werden kann.

### Aktueller Stand und Einschränkungen

Der Walking Skeleton bildet eine funktionsfähige, dateibasierte Multi-Provider-Kaskade aus Deepgram Nova-3, DeepL Translation API und ElevenLabs Flash v2.5 ab.

Die aktuelle Implementierung unterstützt die Übersetzungsrichtung **Deutsch → Englisch** mit vorab aufgezeichneten WAV-Dateien.

Bisher wurde eine konkrete Provider-Kombination aus Deepgram, DeepL und ElevenLabs erfolgreich getestet.

Folgende Funktionen sind noch nicht umgesetzt:

- Kontinuierliche Verarbeitung eingehender Audiostreams
- Bidirektionale Live-Telefonübersetzung
- Vollständige Integration in einen gemeinsamen S2S-/Cascade-Benchmark Runner
- Automatisierter Vergleich verschiedener Provider-Kombinationen
- Umfassende Streaming-Metriken, beispielsweise Time to First Audio und Turn Gap

Die bisher gemessenen Zeiten beschreiben die Verarbeitung einer vorhandenen Audiodatei. Sie stellen noch keine Echtzeit- oder Streaming-Latenzen einer Telefonverbindung dar.

### Geplante Weiterentwicklung

Die nächsten Entwicklungsschritte sollen die Kaskade schrittweise in Richtung einer echtzeitfähigen Übersetzungslösung erweitern.

**Streaming-Verarbeitung**

Die Verarbeitung soll von vollständigen Audiodateien auf eine fortlaufende Audioübertragung erweitert werden.

Dafür sind folgende Schritte vorgesehen:

- WAV-Testdateien in Audio-Chunks aufteilen und zeitlich getaktet übertragen.
- Streaming Speech-to-Text über eine WebSocket-Verbindung integrieren.
- Erkannte Textabschnitte fortlaufend übersetzen.
- Übersetzte Textabschnitte schrittweise in Audio umwandeln.
- Streaming-Latenzen wie Time to First Audio und Turn Gap erfassen.

**Gemeinsame Benchmark-Architektur**

Zusätzlich soll die bestehende Kaskade in die geplante gemeinsame Benchmark-Architektur eingebunden werden.

Dafür sind folgende Schritte vorgesehen:

- Eine gemeinsame Candidate-Schnittstelle für S2S- und Kaskadenlösungen abstimmen.
- Einen eigenständigen Cascade Candidate zur Einbindung der vollständigen Kaskade vorsehen.
- Die Kaskadenlogik für den Aufruf durch den gemeinsamen Benchmark nutzbar machen.
- Einheitliche Ergebnisstrukturen und Metriken festlegen.
- Einen gemeinsamen Benchmark Runner für unterschiedliche Übersetzungsarchitekturen bereitstellen.
- Weitere Anbieter und Kaskadenkonfigurationen für zukünftige Vergleiche integrieren.
