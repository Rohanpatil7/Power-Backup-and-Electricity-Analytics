# External Public Data Sources

Per Annexure A.2 of `PalmGrove-BRD-v1.0.pdf`, the following public data sources are used alongside the client's meter readings (December 2025 – November 2026). All public data is stored untouched without manual edits.

| Data Source | Official Title / Description | URL / Endpoint | Coverage Period | Access Date | Missing Days / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Open-Meteo** | Historical Weather API (Daily Temp: Max, Min, Mean for Gurugram: 28.4595°N, 77.0266°E) | `https://archive-api.open-meteo.com/v1/archive?latitude=28.4595&longitude=77.0266&start_date=2025-12-01&end_date=2026-11-30&daily=temperature_2m_max,temperature_2m_min,temperature_2m_mean&timezone=Asia%2FKolkata` | 2025-12-01 to 2026-11-30 | 2026-12-31 | Free, no API key required. Verify missing days after loading into DuckDB/pandas. |
| **HERC / DHBVN Tariff Order** | Haryana Electricity Regulatory Commission (HERC) Tariff Order for DHBVN (Gurugram) | `https://www.uhbvn.org.in/staticContent/documents/Tariff.pdf` | FY 2026–27| 2026-12-31 | Exact tariff category (e.g., Bulk Supply / Residential) pending confirmation from Neha Arora / bill format. |
| **HERC / DHBVN Tariff Order** | Haryana Electricity Regulatory Commission (HERC) Tariff Order for DHBVN (Gurugram) | `https://uhbvn.org.in/staticContent/documents/HERC/2026/02_APR_2025_26_01GC.pdf`  | FY 2025–26| 2026-12-31 | Exact tariff category (e.g., Bulk Supply / Residential) pending confirmation from Neha Arora / bill format. |
