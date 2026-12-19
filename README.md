# RDU Radar — India → Raleigh-Durham (Dec 2026)

Live, shareable one-way flight dashboard for **RDU** from Indian cities, 27–31 Dec 2026.
Ranked for a first-time US visitor: one ticket, no airport changes, 2 checked bags where possible, ≤35h, ≤₹1 lakh.

- **Page:** https://akash211.github.io/rdu-flight-radar/
- **Data:** `data.json` in this repo, refreshed every 3 hours by the Hermes scanner on the Oracle VM.
- **Source:** LetsFG live flight search + offer-page verification of bags, airport sequence and on-time records.

The page's Refresh button re-reads `data.json` (cache-busted). The scheduled check writes new data and pushes it here.
Prices move; confirm bags, fare rules and the final price at booking.
