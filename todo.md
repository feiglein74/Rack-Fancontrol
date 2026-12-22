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

## 2. Edge Case "SNMP schon beim Boot tot" — umgesetzt, Gerätetest offen

War: Ist SNMP schon beim Start tot, feuert der Auto-Arm nie, climate bleibt ggf.
auf OFF und der 50 %-Watchdog griff nicht (Bedingung `mode != OFF`).

Umgesetzt in `rack-fancontrol.yaml`:

- Watchdog greift jetzt auch im OFF-Modus, solange `auto_cool_started` noch
  false ist ("nie gearmt & blind").
- `auto_cool_started` wird beim ersten gültigen (nicht-NaN) Wert gesetzt,
  unabhängig vom climate-Modus.
- "Kühlung Status" meldet in dem Fall STÖRUNG statt "Manuell".

Nebenwirkung: Ist SNMP seit dem Boot tot, lässt sich nicht manuell übersteuern —
der Watchdog schreibt alle 10 s wieder 50 %.

- Offen: am Gerät testen (falsche MikroTik-IP setzen, neu starten, prüfen dass
  Status = STÖRUNG und Lüfter auf 50 % bleiben).

## 3. Rotes X im lokalen Web-UI — verworfen

`web_server: version 3` rendert binary_sensors zustandsunabhängig gleich; ein
rotes X bei Störung ist ohne fragiles Custom-CSS nicht machbar. Das Rot lebt in
Home Assistant (`device_class: problem`); lokal ist die Textzeile "Kühlung Status"
der Melder. **Bewusst so belassen** — nur hier notiert, damit es nicht nochmal
aufgemacht wird.
