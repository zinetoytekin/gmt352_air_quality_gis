
## 1. Problem Definition
Air pollution is a major health and environmental problem in big cities because of traffic, heating, and industry. Most air quality sensors only share raw numbers without showing which districts or sensitive places (like schools and hospitals) are affected.

This project designs a geospatial database system that combines air quality measurements (PM2.5, PM10, NO2) with city district and sensitive zone data. It helps detect high pollution levels and send early warnings to citizens, especially vulnerable groups.

---

## 2. UN Sustainable Development Goals (SDG) Linkage
This system supports **SDG 11 (Sustainable Cities and Communities)** and **SDG 3 (Good Health and Well-being)**:
* **SDG Indicator 11.6.2:** Annual mean levels of fine particulate matter (PM2.5 and PM10) in cities (population weighted).
* **SDG Target 3.9:** Reduce deaths and illnesses caused by air, water, and soil pollution.

**How Our System Helps:**  
The database links station readings (PM2.5 and PM10) to city districts and their population data. Using SQL queries, we can calculate population-weighted pollution averages for each district and find areas that exceed WHO and EU limits.

---

## 3. Literature Review (Scopus Paper)
* **Paper:** *Localizing SDG 11.6.2 via Earth Observation, Modelling and Spatial Analysis*, Remote Sensing, 15(4), 1082 (2023).
* **Scopus Link:** [View on Scopus](https://www.scopus.com/pages/publications/85149239691?origin=resultslist)
* **Main Findings:** Measuring SDG 11.6.2 accurately requires combining local PM2.5 levels with city population data, because pollution changes a lot between different districts. The study also highlights comparing local readings with WHO (15 µg/m³) and EU (25 µg/m³) limits.
* **How We Used It in Our Design:**
  1. **Population-Weighted Schema:** Our `DISTRICT` table stores `population` and `area_km2` and connects to `MONITORING_STATION`, so we can calculate population-weighted PM2.5 averages with SQL.
  2. **Threshold Alerts:** We used the WHO/EU limits (25 µg/m³ for early warnings and 50 µg/m³ for critical alerts) in our `ALERT` logic to warn people near `SENSITIVE_ZONE` locations.

---

## 4. Legal and Ethical Aspects
* **Data Privacy (KVKK / GDPR):** Users share contact details and district preferences to get alerts. The system collects only minimal data, asks for user consent, and keeps analytical reports anonymous.
* **Regulations & Open Data:** Pollution limits follow Turkey's national air quality regulation (*Hava Kalitesi Değerlendirme ve Yönetimi Yönetmeliği*), EU Directive 2008/50/EC, and WHO guidelines. Open datasets (OpenAQ under CC BY 4.0, OpenStreetMap under ODbL) are used with proper credit.
* **Transparency & Fairness:** Each station stores its operational status (`Active`, `Maintenance`, `Faulty`) to avoid false alarms. The system monitors all city districts fairly and prioritizes vulnerable groups near schools, hospitals, parks, and elderly care centers.

---

## 5. Mini-World, Stakeholders, and Requirements

### Mini-World
The system models a city divided into **Districts** with fixed **Monitoring Stations** that record regular **Air Quality Measurements** (PM2.5, PM10, NO2, and AQI level). Districts also contain **Sensitive Zones** (schools, hospitals, parks, and elderly care centers). When pollution passes a limit, the system creates **Alerts** and notifies subscribed **Users**.

### Stakeholders (Actors)
* **Citizens / Vulnerable Groups:** Check local air quality, subscribe to districts, and receive early warnings (vulnerable citizens get priority health advice).
* **Urban Planners / Environmental Officers:** Create SDG 11.6.2 reports and analyze pollution around sensitive zones.
* **System Administrator:** Manages station records, tracks faulty sensors, updates limits, and maintains the database.
* **Monitoring Stations (Sensors):** Send regular pollutant readings (PM2.5, PM10, NO2) to the system.

### Main Requirements
* Store and manage each station's location (latitude, longitude), installation date, and status.
* Collect, check, and save regular pollutant readings (PM2.5, PM10, NO2, AQI level) for each station.
* Automatically create, escalate, and close alerts when PM2.5 goes above 25 µg/m³.
* Let users check air quality near sensitive zones and get alerts for their subscribed districts.
* Generate summary SQL reports (including population-weighted PM2.5 per district) to track SDG 11.6.2.

---

## 6. System Design & Database
All diagrams are in the `diagrams/` folder:
* **Entity-Relationship (ER) Diagram:** `diagrams/er_diagram.png` (6 tables: `DISTRICT`, `MONITORING_STATION`, `AIR_QUALITY_MEASUREMENT`, `SENSITIVE_ZONE`, `ALERT`, `USER`)
* **Use-Case Diagram:** `diagrams/use_case_diagram.png`
* **State-Machine Diagram:** `diagrams/state_machine_diagram.png`
* **Sequence Diagram:** `diagrams/sequence_diagram.png`

The database is built with **SQLite** (`database/air_quality.db`) using Python. It includes over 200 rows per table (1,896 records in total), combining simulated Istanbul data with **144 real hourly OpenAQ measurements** from Kadıköy (`KadikoyB-7`), along with 5 analytical SQL queries (`database/run_queries.py`).

---

## 7. Repository Structure
```text
├── README.md
├── diagrams/       # ER, Use-Case, State-Machine, and Sequence diagrams
├── database/       # SQLite database, Python scripts, OpenAQ CSV data, and SQL queries
└── report/         # Final project report (max 10 pages)
