# RDU Radar — India → Raleigh-Durham (Dec 2026)

Live, shareable one-way flight dashboard for **RDU** from Indian cities, 27–31 Dec 2026.
Ranked for a first-time US visitor: one ticket, no airport changes, 2 checked bags where possible, ≤35h, ≤₹1 lakh.

- **Live page:** https://htmlpreview.github.io/?https://github.com/akash211/rdu-flight-radar/blob/main/rdu2.html
- **Data:** https://raw.githubusercontent.com/akash211/rdu-flight-radar/main/data.json
- **Refresh:** page reads GitHub's Contents API (uncached, instant); the Refresh button fetches fresh data immediately, auto-refresh every 10 minutes.
- **Schedule:** Hermes checks one watched city-date every 3 hours with LetsFG `check_price`; when a fare drops ≥10% it runs a full verification search (bags, airports, first-US connection) and only then alerts Akash on Telegram.
- **Watched city-dates:** DEL 27–31 Dec, BLR 28 Dec, HYD 27–28 Dec, CCU 27 Dec, BOM 27 Dec.

Prices move; confirm bags, fare rules and the final price at booking.
