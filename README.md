# Brauprotokoll-App (Jucherbräu)

Einfache Web-App zum Erfassen von Brautagen am Handy oder PC.
Die Protokolle werden über die GitHub-API als JSON in einem **privaten** Repository gespeichert.
Dieses Repository enthält nur den App-Code – keine Daten und keine Zugangsschlüssel.
Der Schlüssel (Fine-grained Token) wird nur im Browser des jeweiligen Geräts gespeichert.

## Auf dem Handy installieren
1. https://dsopfer.github.io/jucherbraeu-app/ in Chrome öffnen.
2. Im Chrome-Menü (⋮) **„App installieren“ / „Zum Startbildschirm hinzufügen“** wählen.
3. In der App ⚙ antippen und den Zugriffsschlüssel eintragen.

Die App startet danach auch ohne Internet. Laden und Speichern der Protokolle braucht eine Verbindung;
Eingaben ohne Verbindung bleiben als Entwurf auf dem Gerät und können später gespeichert werden.
Nach einem Update zeigt die App die neue Version beim zweiten Öffnen.

## Gärung, Abfüllung, Verkostung
- Die Liste zeigt pro Sud die Phase (Gärung, Reifung / Verkostung, Abgeschlossen, Test) und **⏰ Erinnerungen**:
  Gärtemperatur, wenn die letzte Messung 2 Tage oder älter ist; Abfüllung ab 14 Tagen nach dem Brautag;
  Verkostung ab 14 Tagen nach der Abfüllung. Die Tage stehen oben im Code (`TAGE_MESSUNG`, `TAGE_ABFUELLUNG`, `TAGE_VERKOSTUNG`).
- Beim Öffnen eines bestehenden Protokolls sind die Abschnitte der aktuellen Phase schon aufgeklappt.
- *Gärung:* **+ Messung (jetzt)** setzt die aktuelle Zeit und übernimmt die Soll-Temperatur; Dichte (°P oder SG) ist optional.
- *Abfüllung:* Gebinde als Liste (Anzahl × Grösse). Die abgefüllten Liter werden daraus berechnet,
  „Haltbar bis“ wird mit 6 Monaten nach der Abfüllung vorgeschlagen (beides änderbar).
- **Sud abschliessen** prüft die mit * markierten Felder: mindestens eine Gärtemperatur, Abfülldatum, Liter, Gebinde,
  Verkostungsdatum und Gesamtnote. Fehlt etwas, zeigt die App die Liste und klappt die Abschnitte auf.

## Testprotokolle
Unter *Allgemein* das Häkchen **Testprotokoll** setzen. Testprotokolle haben keine Erinnerungen, brauchen keine
Pflichtfelder und werden von `holen.py` nicht nach Sude.xlsx übernommen. Beim ersten Speichern eines Suds mit „Test“ im
Namen fragt die App nach. Alte Protokolle ohne Häkchen gelten als Test, wenn der Sudname mit „Test“ beginnt.
