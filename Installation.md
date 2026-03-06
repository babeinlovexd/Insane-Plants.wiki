# 🛠️ How to Install (Hard- & Software)

Damit das Insane Plant System fehlerfrei und sicher läuft, gibt es beim Aufbau und bei der Software-Einrichtung ein paar Dinge zu beachten.

## 1. Hardware-Vorbereitungen
* **Stromversorgung (7-24V):** Nutze ein Netzteil mit 7V bis 24V (z. B. ein klassisches 12V oder 24V Netzteil). Der integrierte MP1585 Step-Down Converter wandelt diese Eingangsspannung direkt auf dem Board in feste 5V um, welche den Wemos D1 Mini und die Pumpen versorgen. Achte darauf, dass das Netzteil ausreichend Leistung liefert, um Stromspitzen abzufangen.
* **Leiterbahnen:** Die Haupt-Stromversorgung der Platine (ab Revision 1.1) nutzt 1,34 mm dicke Leiterbahnen, um Spannungsabfälle bei den 5V-Pumpen unter Volllast zu minimieren.
* **Entkopplung:** Vergiss beim Löten nicht die 100nF SMD-Kondensatoren (Größe 1210). Diese müssen so nah wie möglich an den ICs (Schieberegister und Multiplexer) sitzen, um das Signal sauber zu halten.

## 2. Software-Einrichtung (ESPHome)
Das System nutzt ein modulares Konzept. Du benötigst zwei Dateien in deinem ESPHome-Verzeichnis:
1. `insane-plant.yaml` (Die Hauptdatei, in der das Board und die Hubs definiert sind).
2. `plant_module.yaml` (Die Schablone, die für jede der 10 Pflanzen automatisch geladen wird).

**Die Secrets anpassen:**
Bevor du kompilierst, musst du in deiner `secrets.yaml` zwingend folgende Passwörter hinterlegen:
```yaml
api_encryption_key: "DEIN_KEY"
ota_password: "DEIN_OTA_PASSWORT"
wifi_ssid: "DEIN_WLAN_NAME"
wifi_password: "DEIN_WLAN_PASSWORT"
ap_password: "DEIN_FALLBACK_PASSWORT"