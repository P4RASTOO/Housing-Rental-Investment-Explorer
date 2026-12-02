<img width="542" alt="Screenshot 2023-10-23 at 11 51 00 PM" src="https://github.com/P4RASTOO/Challenge_06/assets/132952512/ae15f02f-dab8-46ad-ae0c-fe1627f7bfe9">


# 🏙️ San Francisco Housing Rental & Investment Explorer

![Python](https://img.shields.io/badge/Python-0F4C5C?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-133B46?style=for-the-badge&logo=pandas&logoColor=white)
![hvPlot & GeoViews](https://img.shields.io/badge/hvPlot%20%26%20GeoViews-C85A32?style=for-the-badge&logo=plotly&logoColor=white)
![HTML5 & Canvas](https://img.shields.io/badge/HTML5%20%26%20Canvas-2D6A4F?style=for-the-badge&logo=html5&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-182226?style=for-the-badge&logo=github&logoColor=white)

> **🏡 Live Interactive Market Dashboard:** [https://p4rastoo.github.io/Housing-Rental-Investment-Explorer/](https://p4rastoo.github.io/Housing-Rental-Investment-Explorer/)

---

## 🔑 Executive Summary: What This Project Does

This project evaluates **San Francisco residential real estate and rental market performance (2010–2016)** across 73 neighbourhoods to pinpoint high-yield buy-and-rent acquisition targets:

1. **🏘️ Housing Supply & Inventory Growth:** Aggregated annual census housing units to track citywide residential stock expansion from `2010` to `2016`.
2. **💵 Acquisition Cost vs. Rental Income:** Compared average **sale price per square foot** against **gross monthly rent** to measure cash-flow compression and rent growth velocity.
3. **📊 Neighbourhood-Level Underwriting:** Built interactive `hvPlot` time-series charts with a neighbourhood selector to compare submarket appreciation against local rent trajectories.
4. **🗺️ Geospatial Market Mapping:** Plotted 73 San Francisco neighbourhoods in `GeoViews` using latitude/longitude coordinates, sizing bubbles by **sale price per square foot** and coloring by **gross rent**.
5. **🌐 Interactive Investment Dashboard:** Deployed a live browser-based screening tool on GitHub Pages so investors can compare submarket cap-rate proxies and rent-to-price ratios in one click.

---

## 📈 Market Findings & Underwriting Highlights

| Market Metric | Submarket / Timeframe | Real Estate Insight |
| :--- | :--- | :--- |
| 🏗️ **Residential Inventory** | `2010` → `2016` Citywide | Expanded steadily from **372,560** to **384,242** housing units |
| 📉 **Price Dip vs. Rent Surge** | `2010` → `2011` Market Shift | Avg. sale price/sq ft dipped (**$369.34 → $341.90**) while gross rent climbed (**$1,239 → $1,530/mo**) |
| 💎 **Highest Acquisition Price** | **Union Square District** | Commanded the highest average valuation at **$903.99 / sq ft** |
| 🏢 **Highest Rental Revenue** | **Westwood Park** | Generated the highest average gross rent at **$3,959.00 / mo** |
| 🔄 **Submarket Price Softening** | **Anza Vista** (`2012` vs. `2016`) | `2016` average sale price/sq ft closed below its `2012` benchmark |
| 🎯 **Top Buy-and-Rent Target** | **Oceanview** | Strongest cash-flow profile (**$2,817/mo** rent vs. **$330.10/sq ft** entry cost; **8.53x** rent-to-price ratio) |

---

## 🗂️ Project Structure

```text
Housing-Rental-Investment-Explorer/
├── 📂 .github/
│   └── 📂 workflows/
│       └── ⚙️ static.yml                          # Auto-deploys GitHub Pages on push to main
├── 📂 data/
│   └── 📂 raw/
│       ├── 📊 sfo_neighborhoods_census_data.csv   # 2010–2016 SF neighbourhood price, rent & units data
│       └── 📍 neighbourhoods_coordinates.csv      # Latitude & longitude coordinates (73 submarkets)
├── 📂 notebooks/
│   └── 📓 san_francisco_housing.ipynb             # Pandas, hvPlot & GeoViews market analysis
├── 📂 reports/
│   └── 📄 sf_housing_summary.txt                  # Executive summary of underwriting findings
├── 🌐 index.html                                  # Interactive SF Housing Rental & Map dashboard
└── 📖 README.md                                   # Real estate analysis overview & live app link
