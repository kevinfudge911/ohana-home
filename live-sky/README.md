# Ohana Live Sky: one weather for Ohana Home, the phone town and the tablet town (Dec 5 2026)

Kevin (voice, Dec 5 ~6:30 PM CT): "Ohana home, Ohana phone, and Ohana tab all need to be on the same kind of weather." "no matter where I'm at, they need to follow me."

- `live-sky.js`: the shared live sky. Place = his phone/tablet's own spot (Heartville sends it; kept 12 hours, moves only after ~1 mile), else home base Billings, MO. Rain/snow = RainViewer radar at that spot (newest 10-minute frame, Universal Blue colors turned back into dBZ); clouds, day/night and wind from Open-Meteo. Cached 3 minutes per ~2 km cell.
- `GET /api/weather/now?lat=&lon=` (sign-in optional): what the Heartville town reads. With his token it saves his spot as settings `member_fix_<id>`.
- `/api/wind` (Ohana Home games, Live Sky, Gathering, chimes): same spot and same corrected sky.
- `live-sky-patch.json`: exact text swaps applied to the live `worker.js` and `app.html` (Live Sky reads every 3 min and uses the server's look; game weather fresh 3 min, max age 8 min).
