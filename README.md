# POWER WEB GIS ⚡🗺️

A comprehensive, high-performance, and bilingual (**English / Persian**) Enterprise Web GIS platform engineered from scratch for visualization, spatial intelligence, data quality auditing, and integrated lifecycle management of electrical distribution networks across **70+ specialized spatial layers**.

🎥 **[Watch All Live Demo Videos on My LinkedIn Profile](https://www.linkedin.com/in/houshmand-moradveisi-63236290/)**

<img width="1503" height="867" alt="نمای کلی" src="https://github.com/user-attachments/assets/19d2c6e0-6466-483c-9ad2-ed751fab4a07" />

---

## 🌟 Core Modules & Key Features

### 📊 Executive & Analytical Dashboard
A decision-support command center delivering real-time operational visibility across all operating counties/districts:
* **Network Overview & County Summaries:** Consolidated asset statistics, grid totals, and drill-down summaries per county/region.
* **Data Health & Critical Fields Auditing:** Automated tracking of overall data health scores alongside layer-by-layer **critical field** completeness and error indicators.
* **GIS Update Rate & Pending Work Orders:** Live tracking of GIS update percentages and monitoring of **unupdated / overdue work orders** to eliminate field-to-office backlog.
* **Change-Tracking Analytics:** Granular monitoring of **spatial changes**, **attribute changes**, **added assets**, and **deleted records** over customizable periods, complete with an interactive **Presentation Mode**.

<img width="1503" height="880" alt="داشبرد1" src="https://github.com/user-attachments/assets/fb6951cb-51d5-4d60-8e73-d04577dc69a4" />

<img width="1221" height="861" alt="داشبورد2" src="https://github.com/user-attachments/assets/29ef9be4-28ad-4cb5-bcb1-791ca5e93580" />


---

### ✏️ Web Spatial Editor & Staged Bulk Editing
Full browser-based editing capabilities eliminating reliance on desktop GIS for daily operational updates:
* **Feature Creation & Geometry Editing:** Draw, insert, modify, and delete spatial features and attributes directly on the web map with layer-specific validation rules.
* **Bulk Editing & Staged Commit Queue:** Select hundreds or thousands of assets (e.g., along a traced feeder) for batch attribute updates, safely held in a staged change queue before transactional commit to the database.

<img width="1503" height="867" alt="ویرایشگر" src="https://github.com/user-attachments/assets/cf9d6581-9ee4-4692-9dd2-fa0b1461f3ad" />


---

### ⚡ Feeder Management, Longest Branch & Network Topology
* **High-Performance Feeder Visualization:** Smooth WebGL rendering of massive MV/LV distribution networks via **MapLibre GL**, featuring dynamic color-coding by feeder and visual highlighting.
* **Longest Branch Detection:** Automated identification, length calculation, and highlighting of the **longest branch** on any selected feeder.
* **Advanced Network Tracing:** Fast upstream, downstream, and point-to-point tracing algorithms calculating exact line lengths and connected equipment from high-voltage substations down to end-consumer meters.

<img width="1503" height="865" alt="تریس" src="https://github.com/user-attachments/assets/1e31a26a-364b-4d85-be80-ac1f845f9270" />

---

### 🧠 Smart Anomaly Detection & Data Quality Inspector
* **Automated Pattern Learning:** Scans enterprise database layers or local CSV files to learn standard attribute patterns and compute a **Field Health Score**.
* **Multi-Category Diagnostics:** Flags missing/null values, duplicates, rare values, typos, and dummy entries with actionable fix suggestions.
* **Spatial Error Heatmaps:** Instantly projects thousands of anomalous records onto a live heatmap to pinpoint problem zones.

<img width="969" height="620" alt="داده نا متعارف" src="https://github.com/user-attachments/assets/b70671c5-0c21-470e-8682-5157b870036e" />

---

### 🎨 Dynamic Multi-Layer Labeling & GPU Thematic Mapping
* **Cartographic Labeling Engine:** Multi-layer attribute labeling with custom typography, auto-adapting halos, and zoom-level visibility controls.
* **GPU-Accelerated Thematic Mapping:** Real-time attribute classification with automatic percentage distributions and custom risk/load color ramps.

<img width="1502" height="869" alt="لیبل و نقشه موضوعی" src="https://github.com/user-attachments/assets/4463e38b-e5f4-4f4a-a4e2-5e85cb993e76" />

---

### 🔍 Enterprise Search Engine (Spatial & Attribute Integration)
A unified query and reporting engine combining complex conditional attribute filters (**Select By Attributes**) with advanced spatial relationships (**Intersect, Within, Buffer, etc.**) across **70+ utility layers** simultaneously—enabling engineers to generate integrated spatial-descriptive reports and highlight matching assets directly on the map.

<img width="923" height="593" alt="مکانی توصیفی" src="https://github.com/user-attachments/assets/6dd6d56d-f8c4-4273-b4ed-33acfea25c2e" />

---

### 📈 BI Report Builder, Smart Export & 70+ Layer Excel Cross-Matching
- **Dynamic Pivot Reports & Charts:** Build interactive multi-region pivot tables and visual charts with direct export of spatial/descriptive data into **Excel, CSV, Shapefile, GeoPackage, and WKT**.
- **Automated Excel Reconciliation:** Upload any operational or work-order Excel sheet and cross-match records against **70+ spatial layers** in seconds—generating structured Excel outputs plus instant **Cluster** and **Heatmap** layers on the map.

<img width="1221" height="861" alt="BI Report Builder & Charts" src="https://github.com/user-attachments/assets/8867e9a9-8f9d-403f-a0f0-ef25c4168211" />
<img width="943" height="619" alt="70+ Layer Excel Cross-Matching" src="https://github.com/user-attachments/assets/9cfd6b0e-bd0e-4e09-95b2-64bb007d41e9" />

---

### ⚙️ Built-In Geoprocessing Toolkit (Geo Process Manager) & Live Import
* **Browser-Based Geoprocessing:** Package standard geodatabases, convert seamlessly across formats (`Excel, CSV, Shapefile, KML, DXF, GeoPackage, GeoJSON, FileGDB`), and run on-the-fly CRS transformations (`UTM / WGS84 / Web Mercator`).
* **Client-Side Spatial Import & Measurement:** Instant rendering of local spatial files (`ZIP, KML, CSV`), precision distance/area measurement tools, and exact Coordinate Jump.

---

### 🔐 Enterprise Authentication & Role-Based Access Control (RBAC)
* Secure authentication architecture with CAPTCHA protection, role/permission management, audit logging, and an integrated Admin Panel.

---

## 🛠️ Technology Stack

* **Frontend:** Next.js, React, TypeScript, Tailwind CSS v4, ECharts
* **Mapping Engine:** MapLibre GL JS (WebGL) with offline tile (`MBTiles`) support
* **Backend:** Python, FastAPI (async REST architecture)
* **Spatial Database:** Enterprise spatial database architectures (PostGIS / Oracle Spatial)

---

## 🔒 Access & Security

This repository serves as a public technical showcase and documentation hub. The full source code, database schema, and live deployment are maintained in a private enterprise repository. For demos, technical discussions, or collaboration inquiries, feel free to connect via **[LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN-URL/)**.
