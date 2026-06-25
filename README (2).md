# Task 4 - Geospatial Data Analysis

**Internship:** VirtualWork (Data Analysis Track)
**Intern:** Sureka Mathivanan

## Objective
Analyze location-based data to identify optimal areas for business expansion. Visualize sales data geographically and detect regions with high demand but low presence using mapping tools.

## Files in this Repository

| File | Description |
|---|---|
| `task4_geospatial_analysis.ipynb` | Main notebook with full geospatial analysis |
| `sales_location_data.csv` | Raw sales, store count, and demand data by city |
| `sales_location_analyzed.csv` | Dataset with engineered opportunity metrics |
| `sales_opportunity_map.html` | **Interactive map** — open in any browser |
| `demand_vs_presence.png` | Scatter plot: demand score vs number of stores |
| `top_opportunity_cities.png` | Top 10 cities ranked by expansion opportunity |
| `sales_by_state.png` | Total sales broken down by state |
| `stores_vs_population.png` | Store presence relative to city population |

## Methodology (based on spatial data fundamentals)

Spatial data combines **attribute information** (sales, stores, population) with **location information** (latitude/longitude), letting us answer not just *what* the numbers are but *where* the opportunities are.

1. **Engineer spatial-business metrics** – Sales Per Capita, Stores Per Million, and a combined **Opportunity Score** (high demand weighted against low store count)
2. **Visualize demand vs. presence** – scatter plot to spot high-demand, low-store-count cities
3. **Rank top opportunity cities** – bar chart of the strongest expansion candidates
4. **Regional sales breakdown** – total sales aggregated by state
5. **Coverage check** – store presence plotted against population to catch under-served areas
6. **Interactive mapping** – Folium map of India with color-coded markers (red = high opportunity, green = strong presence, orange = moderate) plus a demand heatmap overlay

## Key Findings
- Several cities (Trichy, Kanpur, Patna, Bhopal, Salem) show high demand scores but currently have **zero stores** — the clearest expansion gaps
- Coimbatore, Jaipur, and Visakhapatnam have strong demand with only 1 store each — good candidates for a second location
- Major metros already have store presence matching their demand, so expansion there should target micro-gaps rather than new cities
- South India shows a noticeable demand cluster not fully matched by current store density outside major metros

## Tools Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Folium (interactive geospatial mapping)
- Jupyter Notebook

## Reference
Concepts based on spatial data fundamentals — combining location data with attribute data to reveal patterns invisible in non-spatial analysis, using techniques like density mapping and proximity-style scoring.
