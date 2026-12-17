# Checkliste Audios für Testkorpus



#### **Baseline **

B1 = Auskunft / Vertragsklärung Dialog  
B2 = Reklamation / Datenkorrektur Dialog

A  = Agent. Immer Deutsch

K  = Kunde

| Sprache Kunde | B1-K aufgenommen | B1-A aufgenommen |
| --- | --- | --- |
| Arabisch | * [x] | * [x] |
| Bengalisch | * [x] | * [x] |
| Englisch | * [x] | * [x] |
| Estnisch | * [x] | * [x] |
| Französisch | * [x] | * [x] |
| Russisch | * [x] | * [x] |
| Spanisch | * [x] | * [x] |
| Türkisch | * [x] | * [x] |

| Sprache Kunde | B2-K aufgenommen | B2-A aufgenommen |
| --- | --- | --- |
| Arabisch | * [x] | * [x] |
| Bengalisch | * [x] | * [x] |
| Englisch | * [x] | * [x] |
| Estnisch | * [x] | * [x] |
| Französisch | * [x] | * [x] |
| Russisch | * [x] | * [x] |
| Spanisch | * [x] | * [x] |
| Türkisch | * [x] | * [x] |

#### **Robustheits-Kurzchecks**

Baseline-Dialoge bearbeiten.

- Testsprache A festlegen: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
- Testsprache B festlegen: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
- Baseline-Dialog:  ☐ B1 ☐ B2

| Bearbeitung | Sprache A fertig | Sprache B fertig |
| --- | --- | --- |
| Mäßiger Hintergrundlärm | * [ ] | * [ ] |
| Telefoniequalität: 8 kHz | * [ ] | * [ ] |


#### **Einzelfaktorentests bearbeiten **

Für beide Baseline-Dialoge in Sprache A und B. Jede Zelle steht für eine fertige Variante. Immer von der sauberen Baseline ausgehen und nur den angegebenen Faktor verändern.

| Faktor | Belastungsstufe | Sprache A | Sprache B |
| --- | --- | --- | --- |
| Telefonie / Leitung | 8 kHz | * [x] | * [x] |
| Mikrofonzustand | Leichtes Übersteuern | * [x] | * [x] |
| Gerät / Aufnahmesituation | Wenig Hall | * [x] | * [x] |
| Netzwerk | 2 % Paketverlust | * [x] | * [x] |
| Umgebungsgeräusche | Mäßiger Lärm | * [x] | * [x] |
| Lautstärke | Leise | * [x] | * [x] |

| Faktor | Belastungsstufe | Sprache A | Sprache B |
| --- | --- | --- | --- |
| Telefonie / Leitung | 8 kHz mit zusätzlichem Rauschen | * [x] | * [x] |
| Mikrofonzustand | Starkes Übersteuern | * [x] | * [x] |
| Gerät / Aufnahmesituation | Viel Hall | * [x] | * [x] |
| Netzwerk | 10 % Paketverlust | * [x] | * [x] |
| Umgebungsgeräusche | Starker Lärm | * [x] | * [x] |
| Lautstärke | Sehr leise | * [x] | * [x] |


#### Zusätzliche Szenarien

Dieselbe Dialogtranskripte wie für Baseline

- **S1 – Stromrechnung an einer Straße:** Themenwechsel und Zahlenkorrektur einsprechen; Straßenlärm ergänzen.
- **S2 – Schadensmeldung über Telefon:** Langsames Sprechen und Rückfragen einsprechen; Telefoniequalität anwenden.
- **S3 – Reisebuchung im Café:** Namen und Buchungsänderung einsprechen; Cafégeräusche mit Hintergrundsprache ergänzen.

| Kundensprache | S1-K | S1-A | S2-K | S2-A | S3-K | S3-A |
| --- | --- | --- | --- | --- | --- | --- |
| Arabisch | * [ ] | * [ ] | * [ ] | * [ ] | * [ ] | * [ ] |
| Bengalisch | * [ ] | * [ ] | * [ ] | * [ ] | * [ ] | * [ ] |
| Englisch | * [x] | * [ ] | * [x] | * [ ] | * [ ] | * [ ] |
| Estnisch | * [ ] | * [ ] | * [ ] | * [ ] | * [ ] | * [ ] |
| Französisch | * [x] | * [ ] | * [x] | * [ ] | * [ ] | * [ ] |
| Russisch | * [ ] | * [ ] | * [ ] | * [ ] | * [ ] | * [ ] |
| Spanisch | * [x] | * [ ] | * [x] | * [ ] | * [ ] | * [ ] |
| Türkisch | * [ ] | * [ ] | * [ ] | * [ ] | * [ ] | * [ ] |
