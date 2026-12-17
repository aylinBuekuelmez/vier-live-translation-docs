# Google Cloud Dokumentation

# **Kaskade C: Google Cloud (STT + Translate + TTS) – Zusammenfassung**

Stand: 13.12.2026 · Kandidat: `cascade_google` (Provider-String `google+google+google`)

## **1. Überblick**

Audio (WAV) → **Streaming-STT** → Segmente → **Translate** → **TTS (gestreamt)** → Audio-Chunks. Aufbau wie die Deepgram-Kaskade (Deepgram → DeepL → ElevenLabs); der gemeinsame Ablauf liegt in `run_streaming_cascade` (`app.benchmark.streaming_cascade`).

1. **Wichtige **

**Rahmenbedingungen (für alle Teile)**

- **Kein WebSocket.** Google nutzt **gRPC** (bidirektionale Streams) für STT und TTS. Der Code verwendet die offiziellen Python-Clients, kein eigener WebSocket-Code.
- **Authentifizierung:** gcloud Application Default Credentials (`gcloud auth application-default login`). Ein API-Key bzw. ein an ein Service-Konto gebundener Key (`AQ.Ab…`) reichte für TTS nicht (401).
- **Projekt-ID:** `GOOGLE_CLOUD_PROJECT` oder gcloud-Projekt (`gcloud config set project`, `gcloud auth application-default set-quota-project`).
- **Sprachen:** de, en, fr, it, es, pl, bg (Kurzcode → BCP-47, z. B. `de` → `de-DE`). Unbekannte Sprache scheitert im TTS vor dem ersten API-Aufruf (`ValueError`).
- **EU-Verarbeitung** (Auswahlkriterium Datenresidenz): STT `eu`, Translate `europe-west1` über `translate-eu.googleapis.com`.


## **3. STT – i\_google\_stt\_streaming.py**

- Modell **Chirp 3** (`chirp_3`), Speech-to-Text **v2**, Location `eu` → Endpoint `eu-speech.googleapis.com`.
- `streaming_recognize` über gRPC; **Audio muss in Echtzeit-Tempo** gesendet werden. Der Code schickt **100-ms-Chunks** und wartet jeweils bis zum Zeitpunkt, an dem dieses Audio „live" angefallen wäre.
- Eingabe: unkomprimierte **PCM16-WAV**, mono oder stereo (Stereo wird zu Mono gemischt); Format wird explizit als `LINEAR16` angegeben, da ohne WAV-Header gesendet wird.
- Liefert `STTSegment` (Zwischen- und Final-Ergebnisse). Zwischenergebnisse teilen sich die ID mit dem folgenden Final; die ID steigt nur nach einem Final.
- **speech\_final = is\_final**: Google hat kein separates `speech_final` wie Deepgram. `run_cascade` übersetzt jedes `is_final`-Segment sofort; `speech_final` wird dort nicht für Grenzen genutzt.
- **Segmentierung (Stand 15.12.2026):** Chirp 3 liefert nur ein `is_final` am Turn-Ende (Pilot: 1 Segment pro Turn, Turn Gap +1,6 s). Deepgram läuft mit `endpointing=300` und macht jedes `is_final` zu einem Segment. Gleiche Grenzen bei Google: ein stabiler Interim-Text wird zum Final, wenn im gesendeten Audio ≥ 300 ms Pause war (RMS \< 300 pro 100-ms-Chunk) und der Text ≥ 300 ms unverändert ist (`PauseSegmenter`). Wörter, die schon als Segment gesendet wurden, werden aus späteren Interims und aus Googles eigenem Final entfernt (keine Doppelungen). Konfiguration: `GOOGLE_STT_PAUSE_MS` (Standard 300, `0` = nur Googles Finals), `GOOGLE_STT_STABLE_MS` (300), `GOOGLE_STT_VOICE_RMS` (300). In den Metadaten: `stt_segmentation`, `stt_final_segments`, `stt_promoted_segments`, `stt_reconciliation_mismatches`.
- Metadaten für die Latenzmetriken: `audio_started_at_seconds` (source\_start), `audio_finished_at_seconds` (source\_end), `request_id`.
- Abbruch per `cancel_event`; der gRPC-Stream wird im `finally` beendet.
- Grenzen von Google: ca. 25 KB pro Request, ca. 5 Minuten pro Stream. Chirp 3 STT in bg-BG ist laut Google nur Preview.
- Konfiguration: `GOOGLE_STT_LOCATION` (Standard `eu`), `GOOGLE_STT_MODEL` (Standard `chirp_3`).

## **4. Translate – i\_google\_translate.py**

- Cloud Translation **Advanced (v3)**, `translate_text`.
- Signatur exakt wie im Protokoll: `translate(self, text, *, source_language, target_language)`.
- Leerer Text → leerer String (kein API-Aufruf).
- Sprachcodes ohne Region (`de-DE` → `de`).
- **Glossar optional** (`glossary_id`): Ergebnis dann in `glossary_translations`. Glossare müssen am selben Endpoint/derselben Location angelegt werden wie sie genutzt werden (global und EU sind getrennt).
- `warm_up()` baut Verbindung und Authentifizierung vorab auf (außerhalb der Messung); in der Kaskade über `warm_up=True`.
- Konfiguration: `GOOGLE_TRANSLATE_LOCATION` (Standard `europe-west1`, oder `global`), `GOOGLE_TRANSLATE_ENDPOINT`.

## **5. TTS – i\_google\_tts.py**

- **Nur Chirp-3-HD-Stimmen streamen.** Stimmenname: `<Sprache>-Chirp3-HD-<Name>`, z. B. `de-DE-Chirp3-HD-Kore`. Chirp 2 ist ein reines STT-Modell und hat im TTS keine Rolle.
- **Feste Standardstimme „Kore"** in allen Sprachen (laut `list_voices` für de, en, bg, pl, fr, it, es verfügbar), damit Läufe über Sprachrichtungen und Wiederholungen vergleichbar sind.
    - `GOOGLE_TTS_VOICE_NAME` = Kurzname (Standard `Kore`)
    - `GOOGLE_TTS_VOICE` = vollständiger Name, überschreibt alles
- **Streaming:** `streaming_synthesize` (gRPC), erste Anfrage nur Konfiguration, danach Text. Ausgabeformat PCM, **24 kHz**, mono, 16 Bit. Jeder Block geht an `on_chunk` (PCM ohne WAV-Header); ein eventueller WAV-Header im ersten Chunk wird entfernt. Rückgabe ist am Ende eine vollständige WAV-Datei.
- **Fallback:** Stimmen ohne Chirp 3 HD (z. B. Neural2) können nicht streamen. Das ganze Segment wird synthetisiert und als **ein** Chunk gemeldet. Dann entspricht TTFA dem Ende der Synthese; erkennbar an `metadata["tts_streaming"] = False`.
- `synthesize()` (ganzes Segment, `LINEAR16`) wird vom Smoke-Test und vom Fallback genutzt.
- `speaking_rate` (aus `--cascade-tts-speed`) wird übergeben. **Ob Chirp 3 HD das im Streaming zuverlässig umsetzt, ist ungeprüft** – per Hörtest kontrollieren.
- Nötig: aktuelles `google-cloud-texttospeech` (getestet mit 2.38.0): `pip install -U google-cloud-texttospeech`.
- Leerer Text → `ValueError`.

## **6. Kaskade – c\_cascade\_google.py**

- Klasse `CascadeCandidate`, Name `cascade_google`, Architektur `cascade`. Parameter: `warm_up`, `tts_timeout_seconds`, `tts_speed`.
- Ruft `run_streaming_cascade` mit den drei Providern auf; TTS-Chunks kommen über `on_audio_chunk`, fertige Segmente über `on_audio`. Die Kaskade muss dafür **synthesize\_stream** nutzen (sonst kein Chunk-Streaming).
- **TTFA** (`time_to_first_audio_ms`): Start des Audio-Sendens bis zum **ersten hörbaren** TTS-Chunk (Stille wird über `SILENCE_PEAK` ausgeschlossen).
- Zusätzliche Latenzwerte in `metadata` (relativ zu `started_at`, `source_end` = Ende des Audio-Feeds):
    - `turn_gap_ms` = erstes Ziel-Audio − source\_end (kann negativ sein)
    - `completion_lag_ms` = letztes empfangenes Audio − source\_end
    - `tail_latency_ms` = simuliertes Wiedergabe-Ende − source\_end
    - Plausibilitätscheck: TTFA ≈ Länge der Quelle + Turn Gap
- Weitere Metadaten: `tts_streaming`, `time_to_first_chunk_ms`, `time_to_first_complete_segment_ms`, `setup_ms`, Modelle/Locations, `tts_voice`, `tts_speaking_rate`, `skipped_segments`, `google_request_id`.
- Ausgabe-Audio: alle Segmente zu **einer WAV (24 kHz, mono, PCM16)** zusammengefügt.
- `cost_usd` ist `None` (Kosten noch nicht berechnet).
- Die Hilfsfunktionen (`join_wav_segments`, `_load_env`, `is_audible`, …) sind Kopien aus dem Deepgram-Kandidaten und sollten später in ein gemeinsames Modul wandern.


Authentication über die Gcloud Shell: 

gcloud init
gcloud config set project project-7a9dc995-c358-4689-a9b
gcloud auth application-default login
gcloud auth application-default set-quota-project project-7a9dc995-c358-4689-a9b
