# POWER WEB GIS ⚡🗺️

A comprehensive, high-performance, bilingual (**English / Persian**) Enterprise Web GIS platform engineered from scratch for real-time visualization, spatial intelligence, data quality auditing, and integrated lifecycle management of electrical distribution networks across **70+ specialized spatial layers** and **80M+ evaluated spatial records**.

🎥 **[Watch Live Demo Videos on LinkedIn](https://www.linkedin.com/in/houshmand-moradveisi-63236290/)**


<img width="2254" height="1293" alt="01-power-web-gis-overview" src="https://github.com/user-attachments/assets/189d8bfe-f558-42e5-80e2-908a255a48c3" />


---

## 📊 Platform Scale at a Glance

- **80M+** audited spatial & attribute records
- **70+** specialized electrical utility layers (sub-transmission, MV, LV, lighting, and boundaries)
- **900K+** connected customers tracked across urban and rural infrastructure
- **11** operational districts with granular region-level access control and benchmarking

---

## 🌟 Core Modules & Key Features

### 📊 Executive Analytics & Data Health Dashboard
A decision-support command center delivering real-time operational visibility across all operating districts:
- **Enterprise Data Health & Field-Level Auditing:** Automated scoring across **80M+ spatial records**, drilling down from regional KPIs to layer-level gaps and **attribute-level completeness** (auditing 40+ fields per layer) with ranked Top 10 Critical Data Gaps.
- **Work Order & Network Update Tracking:** Live monitoring of GIS update percentages across Engineering, Customers, and Operations domains, isolating **pending / overdue work orders** to eliminate field-to-office backlog.
- **Spatial & Attribute Change Detection:** Granular tracking of **geometry edits**, **attribute changes**, **added assets**, and **deleted records** over customizable time scales, complete with an interactive **Presentation Mode**.
- **Interactive District Benchmarking & Exports:** Head-to-head **radar chart comparisons**, sortable district leaderboards, and one-click multi-format exports (**multi-sheet Excel, CSV, PDF, and ZIP chart packages**).

<img width="1951" height="1273" alt="02-executive-analytics-dashboard" src="https://github.com/user-attachments/assets/2857e65b-79ad-4703-9c66-20690cc27db2" />

<img width="1864" height="1303" alt="03-district-benchmarking-radar" src="https://github.com/user-attachments/assets/38d8b7c1-68c1-46d1-b776-14a73b0708bb" />


---

### ✏️ Web Spatial Editor & Staged Bulk Editing
Full browser-based editing capabilities eliminating reliance on desktop GIS for daily operational updates:
- **Feature Creation & Geometry Editing:** Draw, insert, modify, and delete spatial features and attributes directly on the web map with layer-specific validation rules.
- **Bulk Editing & Staged Commit Queue:** Select hundreds or thousands of assets (e.g., along a traced feeder) for batch attribute updates, safely held in a staged change queue before transactional commit to the database.

<img width="2254" height="1308" alt="04-web-spatial-editor-bulk-edit" src="https://github.com/user-attachments/assets/4d44adcc-be0d-43bc-926c-f33ad35e2d8a" />


---

### ⚡ Feeder Management, Longest Branch & Network Topology
- **High-Performance Feeder Visualization:** Smooth WebGL rendering of massive MV/LV distribution networks via **MapLibre GL**, featuring dynamic color-coding by feeder and visual highlighting.
- **Longest Branch Detection:** Automated identification, length calculation, and highlighting of the **longest branch** on any selected feeder.
- **Advanced Network Tracing:** Fast upstream, downstream, and point-to-point tracing algorithms calculating exact line lengths and connected equipment from high-voltage substations down to end-consumer meters.

<img width="2254" height="1299" alt="05-network-topology-feeder-trace" src="https://github.com/user-attachments/assets/2a98965d-ffc7-4ac2-ab65-8a7e57335503" />


---

### 🧠 Smart Anomaly Detection & Data Quality Inspector
- **Automated Pattern Learning:** Scans enterprise database layers or local CSV files to learn standard attribute patterns and compute a **Field Health Score**.
- **Multi-Category Diagnostics:** Flags missing/null values, duplicates, rare values, typos, and dummy entries with actionable fix suggestions.
- **Spatial Error Heatmaps:** Instantly projects thousands of anomalous records onto a live heatmap to pinpoint problem zones.

<img width="2254" height="1297" alt="06-smart-anomaly-detection-heatmap" src="https://github.com/user-attachments/assets/e0e780e4-2db4-4c7a-b7c8-8553e2949bc8" />


---

### 🎨 Dynamic Multi-Layer Labeling & GPU Thematic Mapping
- **Cartographic Labeling Engine:** Multi-layer attribute labeling with custom typography, auto-adapting halos, and zoom-level visibility controls.
- **GPU-Accelerated Thematic Mapping:** Real-time attribute classification with automatic percentage distributions, density heatmaps, and custom risk/load color ramps.

<img width="2254" height="1297" alt="07-gpu-thematic-mapping-labeling" src="https://github.com/user-attachments/assets/9fe66ea7-c9e6-43ca-a8a5-0bdebfc720f9" />

---

### 🔍 Enterprise Search Engine (Spatial & Attribute Integration)
A unified query and reporting engine combining complex conditional attribute filters (**Select By Attributes**) with advanced spatial relationships (**Intersect, Within, Buffer, etc.**) across **70+ utility layers** simultaneously—enabling engineers to generate integrated spatial-attribute reports and highlight matching assets directly on the map.

<img width="2254" height="1282" alt="08-enterprise-spatial-attribute-search" src="https://github.com/user-attachments/assets/0215d794-4d9b-4d03-a549-cf1ed6089a3a" />

---

### 📈 BI Report Builder, Smart Export & 70+ Layer Excel Cross-Matching
- **Dynamic Pivot Reports & Charts:** Build interactive multi-region pivot tables and visual charts with direct export of spatial/attribute data into **Excel, CSV, Shapefile, GeoPackage, and WKT**.
- **Automated Excel Reconciliation:** Upload any operational or work-order Excel sheet and cross-match records against **70+ spatial layers** in seconds—generating structured Excel outputs plus instant **Cluster** and **Heatmap** layers on the map.


<img width="2254" height="1290" alt="09-bi-report-builder-charts" src="https://github.com/user-attachments/assets/8a9e9a16-e273-4fa4-a979-a8d3c42fbaae" />

<img width="2254" height="1279" alt="10-excel-70-layers-cross-match" src="https://github.com/user-attachments/assets/7bc41aa6-74d2-4756-aeb8-a65275c9506c" />

---

### ⚙️ Built-In Geoprocessing Toolkit (Geo Process Manager) & Live Import
- **Browser-Based Geoprocessing:** Package standard geodatabases, convert seamlessly across formats (`Excel, CSV, Shapefile, KML, DXF, GeoPackage, GeoJSON, FileGDB`), and run on-the-fly CRS transformations (`UTM / WGS84 / Web Mercator`).
- **Client-Side Spatial Import & Measurement:** Instant rendering of local spatial files (`ZIP, KML, CSV, GPX`), precision distance/area measurement tools, and exact Coordinate Jump.

<img width="2254" height="1281" alt="11-geoprocessing-smart-export" src="https://github.com/user-attachments/assets/ec603a67-d00a-489b-802e-50d485f5850e" />


---

### 🔐 Enterprise Authentication & Granular RBAC
- End-to-end security architecture with **Two-Factor Authentication (TOTP 2FA)**, CAPTCHA and rate-limiting protection, temporary contractor account expiration, **region- and module-level RBAC**, security audit logs, and an integrated Admin Panel.

<img width="2254" height="1305" alt="12-enterprise-auth-rbac-admin" src="https://github.com/user-attachments/assets/c9e5e5ae-f7a6-48ac-a269-0746bb7497b9" />


---

## 🛠️ Technology Stack

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS v4, ECharts
- **Mapping Engine:** MapLibre GL JS (WebGL) with offline vector/raster tile (`MBTiles`) support
- **Backend:** Python, FastAPI (async REST architecture)
- **Spatial Database:** PostgreSQL / PostGIS

---

## 🔒 Access & Security

This repository serves as a public technical showcase and documentation hub. The full source code, database schema, and live deployment are maintained in a private enterprise repository. *(District names and operational identifiers in demos are anonymized for data privacy.)*

For live demos, architectural discussions, or collaboration inquiries, connect via **[LinkedIn](https://www.linkedin.com/in/houshmand-moradveisi-63236290/)**.
