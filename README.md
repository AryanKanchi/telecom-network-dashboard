# Telecom Network QoS Analytics Dashboard

An interactive Power BI dashboard analysing mobile network Quality of Service (QoS) across 20 localities in Patna, Bihar — covering signal strength, latency, and data throughput across 3G, 4G, 5G, and LTE network types.

---

## Dashboard Overview

The report contains a main overview page with drill-through capability into individual visuals:

| Visual | Type | Description |
|--------|------|-------------|
| Signal Strength Over Time | Area / Line Chart | Tracks signal strength (dBm) trends across 30 days |
| Median Latency by Network Type | Treemap | Compares median latency (ms) across 3G, 4G, 5G, LTE |
| Median Latency by Location | Geospatial Heatmap | Maps latency hotspots across Patna using lat/long coordinates |
| Signal Strength by Locality | Bar Chart | Ranks 20 localities by aggregated signal strength |
| Network → Locality → Throughput → Signal | Decomposition Tree | Hierarchical drill-down from network type to individual signal readings |

**Slicers:** Network Type · Locality · Data Throughput · Signal Strength

---

## Dataset

**File:** `sampled_3000_rows.csv`  
**Rows:** 3,000  
**Date Range:** May 2023 – June 2023  
**Source:** Publicly available telecom network QoS dataset

### Columns

| Column | Description |
|--------|-------------|
| Timestamp | Date and time of measurement |
| Locality | Area within Patna, Bihar (20 unique localities) |
| Latitude / Longitude | GPS coordinates of measurement point |
| Signal Strength (dBm) | Received signal power in decibels-milliwatts |
| Signal Quality (%) | Signal quality percentage |
| Data Throughput (Mbps) | Download speed in megabits per second |
| Latency (ms) | Round-trip network delay in milliseconds |
| Network Type | 3G / 4G / 5G / LTE |
| BB60C Measurement (dBm) | Signal reading from BB60C spectrum analyser |
| srsRAN Measurement (dBm) | Signal reading from srsRAN software radio |
| BladeRFxA9 Measurement (dBm) | Signal reading from BladeRF SDR device |

---

## Key Insights

- **5G** achieves the lowest median latency at **30.49 ms**, compared to **152.86 ms** for 3G
- **Rajendra Nagar** and **S.K. Puri** show the strongest signal readings among all 20 localities
- **Exhibition Road** and **Fraser Road** have the weakest aggregated signal strength
- Signal strength dropped significantly around **days 5–10**, recovering and stabilising through the rest of the month
- The geospatial heatmap reveals latency concentrations in central Patna near the Ganga riverbank

---

## Tools Used

- **Power BI Desktop** — report design, DAX measures, drill-through pages
- **Microsoft Bing Maps** — geospatial heatmap layer
- **CSV** — raw data source

---

## Screenshots

## Screenshots

### Dashboard Overview
![Overview](screenshots/dashboard_overview_1.png)
![Overview](screenshots/dashboard_overview_2.png)

### Signal Strength Over Time
![Signal Over Time](screenshots/signal_strength_over_time.png)

### Latency by Network Type
![Latency Treemap](screenshots/latency_by_network_type.png)

### Latency Heatmap
![Heatmap](screenshots/latency_heatmap.png)

### Signal Strength by Locality
![Signal by Locality](screenshots/signal_strength_by_locality.png)

### Decomposition Tree
![Decomposition Tree](screenshots/decomposition_tree.png)

---

## How to Use

1. Clone this repository
2. Open `Telecom_Network_Dashboard.pbix` in Power BI Desktop
3. If prompted to locate the data source, point it to `sampled_3000_rows.csv` in this repo
4. Use the slicers on the main page to filter by Network Type, Locality, Throughput, or Signal Strength
5. Click any visual to drill through to the full-page detail view
