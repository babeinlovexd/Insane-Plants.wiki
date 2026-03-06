# ⚙️ Konfiguration & Dashboard-Erklärung

Das Herzstück des Insane Plant Systems ist die smarte Logik. Im Gegensatz zu starren Zeitschaltuhren berechnet das System die Gießmenge exakt und schützt dich mit integrierten Failsafes vor Überschwemmungen. 

Für jede der 10 Pflanzen hast du 4 Parameter, die du direkt im Dashboard (als Zahlenboxen) einstellen kannst, sowie 2 smarte Status-Sensoren zur Überwachung:

## 🎛️ Einstellbare Parameter

### 1. P(x) Kalibrierung (ml pro 10s)
* **Verhalten:** Das ist der wichtigste Wert für die Ersteinrichtung! Jede Pumpe und jeder Schlauch hat einen anderen Widerstand. Lass die Pumpe über den Button "Test-Lauf (10s)" in einen Messbecher laufen und trage hier ein, wie viel Milliliter in diesen 10 Sekunden gefördert wurden.
* **Wertebereich:** Minimum `1`, Maximum `200`.
* **Warum das wichtig ist:** Das System berechnet anhand dieses Wertes die millisekundengenaue Laufzeit für die gewünschte Gießmenge.

### 2. P(x) Menge (ml)
* **Verhalten:** Hier stellst du ein, wie viel Milliliter Wasser die Pflanze bei einem Gießvorgang bekommen soll.
* **Wertebereich:** Minimum `10`, Maximum `500`.

### 3. P(x) Trocken-Schwelle (%)
* **Verhalten:** Die kapazitiven Sensoren messen die Bodenfeuchtigkeit. Fällt der Wert (nachdem der Median-Filter kleine Messfehler geglättet hat) unter die hier eingestellte Prozent-Schwelle, fordert das Modul Wasser an.
* **Wertebereich:** Minimum `0` (Knochentrocken), Maximum `100` (Unter Wasser).

### 4. P(x) Prüf-Intervall (h)
* **Verhalten:** Das System misst die Sensoren zwar jede Minute, aber *gegossen* wird nur, wenn dieses Intervall abgelaufen ist. Es definiert, alle wie viele Stunden die Logik prüft, ob die Trocken-Schwelle unterschritten ist und gegossen werden muss.
* **Wertebereich:** Minimum `1` Stunde, Maximum `336` Stunden (entspricht 14 Tagen).

---

## 📊 Status-Sensoren (Überwachung)
Seit Version 1.3 bietet das Dashboard detaillierte Einblicke in die Automatisierung, ohne dass du in die Logs schauen musst:

### 1. P(x) Letzte Gießung vor (h)
* **Verhalten:** Dieser Sensor zählt die Stunden seit dem letzten Mal hoch, als die Pumpe dieser Pflanze im Auto-Modus angesprungen ist. 
* **Nutzen:** So siehst du auf einen Blick, ob die Pflanze z. B. gestern oder erst vor einer Woche gegossen wurde. Sobald automatisch gegossen wird, springt der Wert wieder auf 0.

### 2. P(x) Nächste Prüfung in (h)
* **Verhalten:** Ein dynamischer Countdown. Er zeigt dir genau, in wie vielen Stunden das System den Feuchtigkeitssensor das nächste Mal ausliest und mit deiner eingestellten "Trocken-Schwelle" abgleicht.

---

### 🛡️ Sicherheitsfeatures (Im Hintergrund)
Das System nutzt im Code versteckte Mechanismen, um Hard- und Software zu schützen:
* **Anti-Inrush-Current:** Wenn nach Ablauf des Intervalls mehrere Pflanzen Wasser brauchen, starten die Pumpen nicht alle gleichzeitig. Pflanze 1 wartet 20 Sekunden, Pflanze 2 wartet 40 Sekunden usw. Das schützt den MP1585 Step-Down Converter und das 7-24V Netzteil vor Überlast-Spitzen beim Anlaufen der 5V-Pumpen.
* **Hardware-Not-Aus:** Egal was die Software berechnet oder ob das WLAN abstürzt – ein hardcodierter Timer zwingt jede Pumpe spätestens nach 60 Sekunden zur Abschaltung.