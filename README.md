<img width="542" alt="Screenshot 2023-10-23 at 11 51 00 PM" src="https://github.com/P4RASTOO/Challenge_06/assets/132952512/ae15f02f-dab8-46ad-ae0c-fe1627f7bfe9">

# 🌉 San Francisco Housing Rental & Investment Explorer

![Python](https://img.shields.io/badge/Python-0F4C5C?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-133B46?style=for-the-badge&logo=pandas&logoColor=white)
![hvPlot & GeoViews](https://img.shields.io/badge/hvPlot%20%26%20GeoViews-C85A32?style=for-the-badge&logo=plotly&logoColor=white)
![HTML5 & Canvas](https://img.shields.io/badge/HTML5%20%26%20Canvas-2D6A4F?style=for-the-badge&logo=html5&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-182226?style=for-the-badge&logo=github&logoColor=white)

> **🗺️ Live Interactive Map & Dashboard:** [https://p4rastoo.github.io/<your-repo-name>/](https://p4rastoo.github.io/<your-repo-name>/)

---

## 🧭 What I Did (In Simple Terms)

I analyzed seven years of San Francisco real estate and rental data (`2010–2016`) to uncover which neighbourhoods offer the strongest balance between monthly rental income and purchase cost:

1. **🏘️ Tracked Housing Supply:** Grouped census housing records by year to see how San Francisco's total housing units expanded from `2010` to `2016`.
2. **💵 Compared Rent vs. Purchase Prices:** Measured average sale price per square foot against gross monthly rent each year to spot market dips and rent surges.
3. **🔍 Built Interactive Neighbourhood Views:** Created interactive `hvPlot` line charts with a neighbourhood selector to compare local trends (like Anza Vista and Ingleside Heights).
4. **📍 Mapped Geospatial Hotspots:** Combined latitude/longitude coordinates with neighbourhood averages in `GeoViews` to visualize price per square foot (bubble size) and gross rent (color).
5. **🚀 Published an Editorial Web App:** Built a clean, interactive browser dashboard deployed automatically via GitHub Pages.

---

## 📌 Key Findings at a Glance

| Analytical Focus | Neighbourhood / Period | Key Insight |
| :--- | :--- | :--- |
| 🏗️ **Housing Supply Trend** | `2010` → `2016` Citywide | Grew steadily from **372,560** to **384,242** units |
| 📉 **Sale Price Dip vs. Rent** | `2010` → `2011` Transition | Price/sq ft dipped (**$369.34 → $341.90**) while gross rent climbed (**$1,239 → $1,530**) |
| 🏷️ **Highest Sale Price / Sq Ft** | **Union Square District** | Averaged **$903.99 / sq ft** across the study window |
| 🏠 **Highest Monthly Gross Rent** | **Westwood Park** | Averaged **$3,959.00 / mo** in gross rent |
| 📊 **Local Divergence** | **Anza Vista** (`2012` vs. `2016`) | `2016` average sale price/sq ft finished below its `2012` level |
| 🎯 **Top Buy-and-Rent Pick** | **Oceanview** | High gross rent (**$2,817/mo**) relative to entry price (**$330.10/sq ft**) |

---

## 🗂️ Project Structure

```text
<your-repo-name>/
├── 📂 .github/
│   └── 📂 workflows/
│       └── ⚙️ static.yml                      # Auto-deploys GitHub Pages on push to main
├── 📂 data/
│   └── 📂 raw/
│       ├── 📊 sfo_neighborhoods_census_data.csv   # Annual SF neighbourhood housing & rent data
│       └── 📍 neighbourhoods_coordinates.csv      # Latitude & longitude coordinates (73 areas)
├── 📂 notebooks/
│   └── 📓 san_francisco_housing.ipynb         # Pandas, hvPlot & GeoViews geospatial analysis
├── 📂 reports/
│   └── 📄 sf_housing_summary.txt              # Plain-text executive summary of findings
├── 🌐 index.html                              # Interactive SF Housing Rental & Map dashboard
└── 📖 README.md                               # Project documentation & live dashboard link
