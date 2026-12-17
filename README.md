# Wisäli

Party-Jump'n'Run für 1 bis 4 Spieler, jeder auf seinem eigenen Handy. Auch alleine spielbar.
Jeder baut einen Block oder eine Falle ins Level, dann rennen alle als kleine Tiere ins Ziel.

- Spielen: die Seite im Browser öffnen, fertig. Keine Anmeldung nötig.
- Als App speichern: im Browser „Zum Home-Bildschirm“ (iPhone: Safari → Teilen) bzw. „App installieren“ (Android).
- Mehrspieler: ein Handy erstellt ein Spiel und zeigt einen Code, die anderen geben ihn ein.
  Die Handys verbinden sich direkt (WebRTC über den öffentlichen PeerJS-Vermittlungsserver), Internet ist nötig.

## Erweitern
In `index.html` stehen Tabellen, die man einfach ergänzen kann:
`CHARS` (Tiere), `OUTFITS` (Hüte usw.), `WORLDS` (Spielwelten), `ITEMS` (Blöcke und Fallen).
