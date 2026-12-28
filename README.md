# POWER WEB GIS ⚡🗺️

A comprehensive, high-performance, bilingual (**English / Persian — LTR / RTL**) Enterprise Web GIS platform engineered from scratch for real-time visualization, **zero-tolerance (`0 mm`) electrical topology diagnostics**, spatial intelligence, cartographic A0 printing, and integrated lifecycle management of electrical distribution networks across **70+ specialized spatial layers** and **80M+ evaluated spatial records**.

🎥 **[Watch Live Demo Videos on LinkedIn](https://www.linkedin.com/in/houshmand-moradveisi-63236290/)**

<img width="2254" height="1293" alt="01-power-web-gis-overview" src="https://github.com/user-attachments/assets/189d8bfe-f558-42e5-80e2-908a255a48c3" />

---

## 📊 Platform Scale at a Glance

- **18,400+ km** of modeled MV & LV electrical distribution lines
- **80M+** audited spatial & attribute records
- **70+** specialized electrical utility layers (sub-transmission, MV, LV, lighting, and boundaries)
- **900K+** connected customers tracked across urban and rural infrastructure
- **11** operational districts with granular region-level access control and benchmarking
- **0 mm** strict electrical topology validation tolerance across full-feeder hierarchies

---

## 🌟 Core Modules & Key Features

### 📊 Redesigned Executive Analytics & 3-Pillar Network Health Dashboard
A completely overhauled decision-support command center uniting **attribute governance** with **electrical connectivity & topology health** across all operating districts:
- **3-Pillar Network Health Scoring:**
  - **Descriptive Health:** Automated field-level auditing across **80M+ spatial records** (40+ fields per layer), isolating layer-level defects and ranked Top 10 Critical Data Gaps.
  - **Power Continuity (Energization Gap):** Live quantification of de-energized line lengths, isolated spans, affected aerial/pad-mounted substations, unpowered clusters, and impacted customers across MV and LV networks.
  - **Loop-Free Topology:** Automated distinction between **Internal Rings**, **Dual-Feed** paths, and **Reverse-Feed** anomalies, backed by district-wide comparison matrices.
- **Work Order & Spatial Change Detection:** Live monitoring of GIS update percentages (Engineering, Customers, Operations), pending/overdue work orders, interactive historical trend comparisons, and geometry/attribute edit tracking—complete with **Presentation Mode**.
- **Interactive District Benchmarking & Exports:** District-by-district drill-down tables, sortable leaderboards, and one-click multi-format exports (**multi-sheet Excel, CSV, PDF, and ZIP chart packages**).


<img width="2254" height="1293" alt="Screenshot 2026-12-28 125310" src="https://github.com/user-attachments/assets/5c46d305-1b98-4a5c-8070-ece585d891e5" />
<img width="2254" height="1312" alt="Screenshot 2026-12-28 125133" src="https://github.com/user-attachments/assets/8186ccc2-2219-4e66-b3e6-737e9bfe7a27" />



---

### ✏️ Zero-Tolerance (`0 mm`) Electrical Web Editor & Live Topology Engine
Browser-based utility editing engineered with real electrical logic—catching digitizing, connectivity, and loop errors **before a single record reaches PostGIS**:
- **Live Flow & Topology Diagnostics (Viewport + Local Queue):** Merges the user's unsaved staging queue with the complete upstream/downstream feeder hierarchy in memory and runs vectorized NumPy node clustering + BFS flow tracing at strict **`0 mm` tolerance**—highlighting connection gaps (down to the centimeter), unenergized spans, live MV+LV power-flow arrows, open switches (`enabled = 0`), and unintended internal loops in real time.
- **Smart Auto-Routing (Interactive & UTM Excel Import):** Stage poles, insulators, and overhead/underground spans in one workflow while automatically reusing existing assets to prevent duplicates, paired with bulk attribute entry in a local staging queue.
- **Smart Auto-Connect, Before/After Diff & Staged Bulk Editing:** Automatically resolves gaps (`Smart`, `Perpendicular ⊥`, or `Endpoint ●` snapping), compares fixed vs. newly introduced faults before commit, and supports transactional batch attribute updates across hundreds or thousands of traced assets.


<img width="2254" height="1294" alt="Screenshot 2026-12-28 125411" src="https://github.com/user-attachments/assets/0a5b20bb-fb28-4740-bb36-655f49387d3a" />

<img width="2254" height="1308" alt="04-web-spatial-editor-bulk-edit" src="https://github.com/user-attachments/assets/4d44adcc-be0d-43bc-926c-f33ad35e2d8a" />

---

### ⚡ Feeder Builder, Network Topology & Engineering Exports
- **Automated Feeder Hierarchy Builder:** Constructs and propagates the complete electrical hierarchy from HV/MV subtransmission substations through MV feeders, distribution transformers, and LV feeders down to individual customer meters.
- **High-Performance Visualization & Longest Branch Detection:** Smooth WebGL rendering of massive MV/LV networks via **MapLibre GL**, dynamic feeder color-coding, and automated detection/length calculation of the **longest branch** on any feeder.
- **Advanced Network Tracing & DIgSILENT Export:** Fast upstream, downstream, and point-to-point tracing for outage impact analysis, producing topologically clean network data ready for **DIgSILENT PowerFactory** exports.

<img width="2254" height="1299" alt="05-network-topology-feeder-trace" src="https://github.com/user-attachments/assets/2a98965d-ffc7-4ac2-ab65-8a7e57335503" />

---

### 🖨️ Cartographic Print Studio & True 300 DPI A0/A1 Atlas Engine
Enterprise-grade map production directly in the browser without external print servers:
- **Tiled Lossless PDF Output up to A0 @ 300 DPI:** Parallel WebGL tile capture with lossless `FlateDecode` PDF assembly, automatic white-paper light-mode color normalization, and dynamic paper-scale symbol compensation.
- **Multi-Sheet Atlas & WYSIWYG Free Layout:** Generates multi-page map books with **Index Key Maps**, **Match Line continuation badges**, UTM (`38N/39N`) / WGS84 coordinate grids, smart anti-collision Persian/English labels, and numbered equipment callout badges synchronized with customizable multi-column legends.

---

### 🧠 Smart Anomaly Detection & Data Quality Inspector
- **Automated Pattern Learning:** Scans enterprise database layers or local CSV files to learn standard attribute patterns and compute a **Field Health Score**.
- **Multi-Category Diagnostics:** Flags missing/null values, duplicates, rare values, typos, and dummy entries with actionable fix suggestions.
- **Spatial Error Heatmaps:** Instantly projects thousands of anomalous records onto a live heatmap to pinpoint problem zones.

<img width="2254" height="1297" alt="06-smart-anomaly-detection-heatmap" src="https://github.com/user-attachments/assets/e0e780e4-2db4-4c7a-b7c8-8553e2949bc8" />

---

### 🎨 Dynamic Multi-Layer Labeling & GPU Thematic Mapping
- **Cartographic Labeling Engine:** Multi-layer attribute labeling with custom typography, rule-based filters, auto-adapting halos, and zoom-level visibility controls.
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

### 🔐 Enterprise Security, Offline Licensing & Server Operations
- **Authentication & Granular RBAC:** End-to-end security with **Two-Factor Authentication (TOTP 2FA)**, CAPTCHA, rate-limiting, strict CSP/OWASP security headers, temporary contractor expiration, **region- and module-level RBAC**, and full security audit logs.
- **Offline Cryptographic Licensing:** Hardware-bound offline licensing (**Ed25519** digital signatures + **AES-256** encrypted vendor keys + **Cython**-compiled protected core binaries) with a standalone desktop License Management Tool.
- **Production Deployment & Control Panel:** Optimized for high-concurrency on-premise Windows Server deployments with a dedicated GUI **Server Control Panel** (one-click Start/Stop/Restart, production build, cache cleanup, and live log streaming).

<img width="2254" height="1305" alt="12-enterprise-auth-rbac-admin" src="https://github.com/user-attachments/assets/c9e5e5ae-f7a6-48ac-a269-0746bb7497b9" />

---

## 🛠️ Technology Stack

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS v4, ECharts
- **Mapping & Cartography:** MapLibre GL JS (WebGL), offline vector/raster tiles (`MBTiles`), custom tiled lossless A0 PDF engine
- **Backend & Topology Engine:** Python, FastAPI (async REST), NumPy (vectorized graph clustering & flow tracing), Cython
- **Spatial Database:** PostgreSQL / PostGIS
- **Security & Licensing:** Ed25519 / AES-256 Cryptography, TOTP 2FA, OWASP/CSP Hardening

---

## 🔒 Access & Security

This repository serves as a public technical showcase and documentation hub. The full source code, database schema, and live deployment are maintained in a private enterprise repository.

For live demos, architectural discussions, or collaboration inquiries, connect via **[LinkedIn](https://www.linkedin.com/in/houshmand-moradveisi-63236290/)**.
