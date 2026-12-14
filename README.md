DGP1.eyJ2IjoxLCJyIjoiMjMzMDg4IiwibiI6IkRpc2hhIFlhbmRlIiwicyI6MTc5NzIyNzM3MTUzMCwiYSI6eyJhMSI6IjI3MjYxNSIsImEyIjoiNjI5OTUuNDEiLCJhMyI6IjIyIiwiYTQiOiI0MS45NyIsImE1IjoiTUgxNTc0LTEsIE1INDc4Ny0xLCBNSDUwNDItMiwgTUg1MTA4LTEsIE1INTEwOC0yLCBNSDU5MzMtMiwgTUg1OTcxLTMsIE1INjMzOS0zLCBNSDkyMjgtMyIsImE2IjoiNjI5OTguOTAiLCJhNyI6IjIzIn0sInQiOnsiYTEiOls1ODQ5NDk2LDU4NDk0OTZdLCJhMiI6WzU4NTMyMzUsNTg1ODY2Ml0sImEzIjpbNjQwMjY0Miw2NDAyODE3XSwiYTQiOls2OTM2MjIxLDY5NDE0MzZdLCJhNSI6WzY5NzI1NzUsNjk3MjU3NV0sImE2IjpbODA2NzA3Miw4MDcxNTAwXSwiYTciOls4MDc2MjM0LDgwNzY0MzZdfSwiY3IiOjM5NDI2MTcsImciOjk3Mjg1NTJ9.1iwlkje

# NOC-3730: Night Shift Handover Analytics & Control Room Dashboard

## Overview
End-to-end Network Operations Centre (NOC) data pipeline, outage & sleeping-cell detection engine, and interactive control-room dashboard analyzing 48 hours of 5-minute telemetry across **480 mobile cells (160 sites)**.

## Verified Assessment Results
| Metric | Result | Rule / Notes |
| :--- | :--- | :--- |
| **A1: Clean Readings** | `272615` | Deduplicated by highest `ingest_seq` per `(cell_id, ts)` (R1) |
| **A2: Total Traffic (GB)** | `62995.41` | Counter delta with restart handling, `1 GB = 10^9 B` (R2, R3) |
| **A3: Unplanned Incidents** | `22` | `>= 2` consecutive `avail_sec=0` intervals, site-merged, outside IST maintenance (R4–R6) |
| **A4: Mean PRB (%)** | `41.97` | Normalized `CHARLIE` ratio (`0–1` -> `0–100%`), excluding nulls (R7) |
| **A5: Sleeping Cells** | `MH1574-1, MH4787-1, MH5042-2, MH5108-1, MH5108-2, MH5933-2, MH5971-3, MH6339-3, MH9228-3` | Zero downlink traffic for >= 2.5 hrs during active daytime windows while `avail_sec=300` |
| **A6: Traffic After Change Request (GB)** | `62998.90` | Updated after ingesting late records (`kpi_late.csv`) |
| **A7: Unplanned Incidents After CR** | `23` | Added site `MH2828` unplanned outage (`2026-12-08 12:15Z–12:55Z`) |

## Multi-Worker Streaming Performance
- **1 Worker:** `5.335s`
- **4 Workers:** `3.328s` (**1.60x speedup**)

## How to Run
1. Open `index.html` directly in any web browser (or serve via `python3 -m http.server 8000`) to explore the 48-hour topology scrubber, incident log, and sleeping-cell evidence.
