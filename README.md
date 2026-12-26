# TankPilot

**Nährlösungs-Rechner und Tagebuch für Hydroponik. Kostenlos, ohne Internet, ohne Konto.**

Du gibst die Füllhöhe in cm ein, TankPilot sagt dir, wie viel Gramm Salz und wie viel Milliliter Säure in den Tank gehören.

## Was die App kann

- **Neu ansetzen:** fertiges Rezept mit Mischanleitung zum Abhaken
- **pH einstellen:** nennt den nächsten kleinen Schritt und erinnert an das Nachmessen
- **Nachfüllen:** sagt dir, ob Wasser reicht oder Nährlösung nötig ist, und warum
- **Eigene Dünger:** Salze, Volldünger und Flüssigdünger nach Etikett eintragen
- **Eigenes Wasser:** rechnet mit deiner Wasseranalyse, von Osmose bis hart
- **Messrunde:** alle Tanks nacheinander messen, danach steht da, was zu tun ist
- **Tagebuch:** Messungen, Verlauf, Notizen und Fotos für bis zu 6 Tanks
- **Pflanzendoktor:** hilft bei Mangel, Überschuss und Schädlingen
- **EC-Anzeige:** Eingabe in mS/cm, µS/cm oder ppm

## So sieht die App aus

| **Übersicht** | **Tank-Seite** | **Neu ansetzen** |
| :---: | :---: | :---: |
| <img src="bilder/1-uebersicht.png" alt="Übersicht mit zwei Tanks, EC, pH und nächstem Schritt" width="240"> | <img src="bilder/2-tank.png" alt="Tank-Seite mit Messwerten und Nährstoffen" width="240"> | <img src="bilder/3-mischanleitung.png" alt="Mischanleitung mit Mengen zum Abhaken" width="240"> |

| **Nachfüllen** | **pH einstellen** | **Pflanzendoktor** |
| :---: | :---: | :---: |
| <img src="bilder/4-nachfuellen.png" alt="Nachfüllen mit Begründung und Schritten" width="240"> | <img src="bilder/5-ph.png" alt="Vorschlag für einen kleinen Säureschritt" width="240"> | <img src="bilder/6-doktor.png" alt="Pflanzendoktor mit Zeichnungen der Blätter" width="240"> |

Die Werte auf den Bildern sind Beispiele. Mengen nicht abschreiben, die App rechnet sie für dein Wasser und deine Dünger aus.

## Neu in 1.7.0

**Wichtig: Fehler bei der pH-Korrektur behoben.** Bis 1.6.0 konnte die App zu viel Säure vorschlagen, wenn der Säurepuffer des Wassers schon verbraucht war. Der pH fiel dann zu tief. Bitte auf 1.7.0 aktualisieren.

- pH senken: kleine, vorsichtige Schritte mit Erinnerung an das Nachmessen
- pH zu niedrig: die App nennt, wie viel frisches Leitungswasser ihn anhebt, bei Osmose- und Regenwasser rät sie zu pH-Plus
- Einrichtung fragt Sorte und Alter der Pflanzen ab und zeigt Fehler sofort an der richtigen Stelle
- Nachfüllen über 10 L: auf zwei Kannen aufgeteilt, Calcium getrennt
- Pflanzendoktor unterscheidet mit Bildern braune Spitzen von braunen Rändern
- Blüte: Ziel-EC jetzt 1,90 (Autoflower 1,80), Nährstoffe der Hauptblüte angepasst. Je nach Wasser verschiebt die App den Zielwert.
- Nur Phosphorsäure im Einsatz: Volldünger ist auch im Wachstum dabei, damit Spurenelemente nicht fehlen
- Eigene Ammonium-Grenze bleibt gespeichert, Erinnerung an das Kalibrieren ist einstellbar

## Installieren

Du brauchst ein Handy mit Android 8 oder neuer.

1. Unter **Releases** die Datei `tankpilot-1.7.0.apk` herunterladen.
2. Die Datei auf dem Handy öffnen.
3. Fragt Android nach „Unbekannte Apps installieren“, für diesen Browser oder Dateimanager erlauben.
4. TankPilot öffnen und die Einrichtung durchgehen.

**Update von 1.6.0:** erst in der App eine Sicherung speichern, dann die neue Datei einfach darüber installieren. Deine Daten bleiben erhalten.

## Das solltest du bereithalten

- Wasserwerte vom Wasserwerk (stehen meist auf dessen Webseite)
- Etiketten deiner Dünger und Säuren
- Maße deines Tanks
- EC- und pH-Messgerät, Feinwaage, Messspritze

## Deine Daten

Alles bleibt auf deinem Handy. Die App hat keine Internet-Berechtigung und kann nichts verschicken.

Speichere ab und zu eine Sicherung: **Einstellungen → App & Sicherung → Sicherung speichern**. Fotos sind darin nicht enthalten.

## Sicherheit und Haftung

- Säuren sind ätzend: Schutzbrille und Handschuhe tragen.
- Säure immer ins Wasser geben, nie umgekehrt.
- Säuren nie miteinander oder mit Chlorreinigern mischen.
- pH und EC immer selbst nachmessen.

Die App ist eine Rechenhilfe ohne Gewähr. Soweit gesetzlich zulässig, wird keine Haftung für Schäden an Gesundheit, Pflanzen oder Sachen übernommen, die aus der Anwendung der Ergebnisse entstehen. Maßgeblich sind die Etiketten und Sicherheitsdatenblätter der verwendeten Produkte.

## Nutzung

© 2026 TankPilot. Alle Rechte vorbehalten. Du darfst die App für den eigenen Gebrauch kostenlos nutzen. Verändern oder weiterverbreiten ist ohne Erlaubnis nicht gestattet.

## Prüfsumme

SHA-256 von `tankpilot-1.7.0.apk`:

```
23bd24d72e240ff3bf84ea50b8d551782227a2714e6c0df8d6527a9e55e2189d
```
