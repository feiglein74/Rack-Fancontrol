# TODO

Offene Punkte aus der SNMP-Failsafe-Arbeit (Commit d52ac27). Der Failsafe selbst
ist fertig und live getestet — hier steht nur, was bewusst offen blieb.

## 1. Lokaler Fallback-Temperatursensor (BME280)

Der Notlauf regelt aktuell stur auf **fixe 50 %**, weil bei SNMP-Ausfall keine
echte Temperatur vorliegt. Ein lokaler Sensor wäre die echte Rückfallebene:
fällt SNMP aus, könnte der Regler auf den lokalen Fühler gegen einen eigenen
Schwellwert regeln statt blind 50 %.

- **Hardware:** BME280 / SHT31 / TMP117 an den bestehenden I²C-Bus (GPIO8/9).
  Kein neuer Pin nötig, kein Adresskonflikt mit dem INA219 (0x40): BME280 =
  0x76/0x77, SHT31 = 0x44, TMP117 = 0x48. **An 3,3 V, nicht 5 V** (wie INA219).
  Alternativ DS18B20 (1-Wire) an GPIO7 + 4,7 kΩ Pullup, wenn eine Kabelsonde in
  den Luftstrom soll.
- **Achtung Logik:** Ambient-/Ansaugtemp ist NICHT die MikroTik-CPU-Temp (PID-Ziel
  ist auf CPU-Temp getunt). Nicht einfach in `rack_max_temp` werfen — als eigenen
  Fallback-Pfad mit eigenem Schwellwert bauen ("SNMP tot → regle auf lokal gegen
  z. B. 35 °C").
- Status: wartet auf Hardware ("muss erst gefunden werden").

## 2. Edge Case "SNMP schon beim Boot tot"

Wenn SNMP bereits beim Start nicht erreichbar ist, bekommt der Sensor nie einen
gültigen Wert → der Auto-Arm (`on_value` → `climate.mode = COOL`) feuert nie →
climate bleibt auf OFF → der 50 %-Interval-Watchdog greift NICHT (Bedingung
`mode != OFF`). Es hält dann nur die `on_boot`-50 % — zufällig dieselbe Zahl,
aber nicht der aktive Failsafe.

- Fix-Idee: Watchdog-Bedingung um "nie gearmt & blind" erweitern, via dem
  bestehenden `auto_cool_started`-Flag.

## 3. Rotes X im lokalen Web-UI — verworfen

`web_server: version 3` rendert binary_sensors zustandsunabhängig gleich; ein
rotes X bei Störung ist ohne fragiles Custom-CSS nicht machbar. Das Rot lebt in
Home Assistant (`device_class: problem`); lokal ist die Textzeile "Kühlung Status"
der Melder. **Bewusst so belassen** — nur hier notiert, damit es nicht nochmal
aufgemacht wird.
