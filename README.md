# 🌿 Agricultural Land Suitability Assessment for Cassava Cultivation
### Akwa Ibom State, Nigeria — Remote Sensing & GIS with Fuzzy Logic

> **Author:** Sunday Kenneth Shaho
> **Tool:** ArcGIS 10.3 | **Technique:** Fuzzy Logic Overlay | **Coordinate System:** WGS 1984 UTM Zone 32N

---

## 📌 Project Overview

This project evaluates which parts of Akwa Ibom State are best suited for cassava cultivation. It combines remote sensing data, soil properties, topography, and climate inputs to produce a land suitability map classified into four FAO-based categories. The goal is to give farmers, investors, and agricultural planners a clear, data-driven picture of where cassava can thrive — and where it can't.

The analysis uses Fuzzy Logic — a GIS technique that scores land suitability on a continuous scale from 0 (not suitable) to 1 (fully suitable) — rather than a simple yes/no classification. This makes the output more realistic, since suitability in agriculture rarely has hard edges.

---

## 🗺️ Study Area

Akwa Ibom State sits in southern Nigeria between longitudes 7°–8°E and latitudes 4°–5°N. It covers 7,249 sq km and borders Rivers State to the east, Cross River State to the west, and Abia State to the north. The Gulf of Guinea defines its southern coastline.

**Climate**
- Annual rainfall: ~2,500 mm (wet season: March–October, with an August break)
- Temperature: 22°C–30°C year-round
- Relative humidity: ~80%

**Terrain**
- Gently undulating coastal plain sands
- Average elevation: ~90 m above sea level
- Dominant soil orders: Ultisols and Alfisols — highly weathered, arable, but prone to leaching

Cassava is already the dominant crop here, with an average yield of 15,870 metric tonnes per hectare (2012 data). About 79% of farmers practice mixed cropping, with yam, maize, pumpkin, and cocoyam as common companions.

---

## 🎯 Objectives

1. Build a cassava land suitability map by overlaying 11 suitability criteria using fuzzy logic
2. Classify the study area into four FAO suitability categories (S1, S2, S3, N)
3. Calculate the total area covered by each suitability class
4. Identify the zones most suitable for cassava cultivation and make findings useful to local stakeholders

---

## 🧪 Suitability Factors & Data Sources

Eleven criteria were selected based on cassava's agronomic requirements. The table below lists each factor, its category, and where the data came from.

| S/N | Category | Factor | Source |
|:---:|:---|:---|:---|
| 1 | Climate | Rainfall (mm) | AQUASTAT / FAO |
| 2 | Land Access | Land Use / Land Cover (LULC) | Esri 10m Land Cover (Living Atlas) |
| 3 | Soil | Soil Texture | ISRIC — SoilGrids |
| 4 | Soil | Soil pH | ISRIC — SoilGrids |
| 5 | Soil | Soil Organic Carbon — SOC (g/kg) | ISRIC — SoilGrids |
| 6 | Soil | Cation Exchange Capacity — CEC (cmol+/kg) | ISRIC — SoilGrids |
| 7 | Soil | Total Nitrogen (g/kg) | ISRIC — SoilGrids |
| 8 | Soil | Phosphorous (mg/kg) | ISRIC — SoilGrids |
| 9 | Soil | Potassium (cmol+/kg) | ISRIC — SoilGrids |
| 10 | Topography | Slope (degrees) | 2014 ASTER DEM |
| 11 | Topography | Elevation (m) | 2014 ASTER DEM |

**Why these factors?**
- Cassava needs 1,000–2,000 mm of annual rainfall but can tolerate as little as 500 mm
- It grows best on medium-textured soils (sandy loam to loam) with good drainage
- Optimal soil pH sits between 4.0 and 6.0 — moderately acidic
- Nitrogen drives canopy development; phosphorus supports tuber formation; potassium regulates carbohydrate transport
- Slopes above 15% increase erosion risk and reduce suitability
- Elevation affects temperature and solar radiation availability

---

## ⚙️ Methodology

### Step 1 — Standardise Each Factor with Fuzzy Linear Membership Function (FLMF)

Every input layer was rescaled to a 0–1 membership scale using the **Fuzzy Linear Membership Function** in ArcGIS Spatial Analyst. A value of **0** means the land does not meet the criterion (not suitable). A value of **1** means it fully meets the criterion (optimal suitability). Everything between 0 and 1 sits in the transition zone.

LULC and Soil Texture — both categorical datasets — were reclassified first using the **Reclassify** tool before applying the membership function.

The min/max values for each criterion were set based on peer-reviewed literature on cassava suitability requirements:

| S/N | Factor | Cell Value Range | Fuzzy Membership (min / max) |
|:---:|:---|:---|:---|
| 1 | Rainfall (mm) | 1,559 – 3,045 | Max: 1,500 / Min: 3,000 |
| 2 | LULC | WB, Builtup, Wetland, Bare, Forest, Rangeland, Farmland | Max: 5 / Min: 4 |
| 3 | Soil Texture | Clay, Sandy Loam, SCL, Sandy Clay, Clay Loam, Loam | Max: 3 / Min: 2 |
| 4 | Soil pH | 4 – 6 | Max: 6.0 / Min: 4.0 |
| 5 | SOC (g/kg) | 12 – 135 | Max: 20 / Min: 15 |
| 6 | CEC (cmol+/kg) | 3 – 37 | Max: 16 / Min: 5 |
| 7 | Total Nitrogen (g/kg) | 0.985 – 3.9 | Max: 2 / Min: 1 |
| 8 | Phosphorous (mg/kg) | 5 – 40 | Max: 25 / Min: 6 |
| 9 | Potassium (cmol+/kg) | 0.091 – 1.72 | Max: 0.5 / Min: 0.1 |
| 10 | Slope (degrees) | 0 – 24.7 | Max: 15 / Min: 20 |
| 11 | Elevation (m) | -10.9 – 145.9 | Max: 100 / Min: 120 |

> Water-covered areas were excluded from all soil raster layers to avoid misleading results.

---

### Step 2 — Overlay All Layers with Fuzzy Gamma Operator

After standardisation, all 11 layers were combined using the **Fuzzy Overlay** tool with the **Gamma operator (γ = 0.985)**.

The Fuzzy Gamma operator is an algebraic blend of Fuzzy Product (which decreases overall output) and Fuzzy Sum (which increases it). Gamma sits between those two extremes:

```
Result = (Fuzzy Sum)^γ × (Fuzzy Product)^(1−γ)
```

A gamma value close to 1 (like 0.985) tilts the result toward Fuzzy Sum, which is appropriate here because having several strong suitability factors should increase the overall score. Research confirms that Gamma 0.9+ yields the highest predictive accuracy for this type of overlay.

Before overlaying, all rasters were resampled to **30m × 30m** resolution and projected to **WGS 1984 UTM Zone 32N**.

---

### Step 3 — Classify the Output

The fuzzy overlay output ranged from 0 to 0.99. **Jenks Natural Breaks** classification in ArcGIS was then applied to group the continuous output into four FAO-standard suitability classes:

| Class | Rating | Colour |
|:---|:---|:---|
| S1 | Highly Suitable | Dark Green |
| S2 | Moderately Suitable | Bright Green |
| S3 | Marginally Suitable | Yellow |
| N | Not Suitable | Red |

---

## 📊 Results

| S/N | Suitability Class | Area (ha) | % of Study Area |
|:---:|:---|---:|:---:|
| 1 | Highly Suitable (S1) | 97,396.02 | 15% |
| 2 | Moderately Suitable (S2) | 158,041.36 | 24% |
| 3 | Marginally Suitable (S3) | 61,946.19 | 10% |
| 4 | Not Suitable (N) | 332,131.94 | 51% |

**Key takeaways:**
- 39% of Akwa Ibom State (S1 + S2 combined) can support cassava cultivation at good to optimal levels
- The southern and southeastern zones show the strongest suitability, driven by better soil conditions and slope characteristics
- 51% of land is classified as not suitable — much of it due to wetlands, built-up areas, or poor soil conditions that fall outside cassava's tolerance thresholds

---

## 🖥️ Interactive Visualisation

The final suitability map has been converted into a **self-contained, animated HTML portfolio piece** built without any external libraries.

**Features:**
- Animated glow effect per suitability class (canvas-based, pixel-accurate)
- Hover tooltips showing suitability class and colour code anywhere on the map
- Click legend items to toggle individual classes on and off
- Play/pause animation control
- Pure CSS colour ramp (no white background issues)
- Embedded coordinate reference grid values and projection info

> 📁 See (https://geointel101.github.io/Suitability-Analysis-/Cassava_Suitability_Animated_Kenneth_Sunday_Shaho) — open directly in any browser, no server needed.

---

## 🛠️ Tools & Software

| Tool | Purpose |
|:---|:---|
| ArcGIS 10.3 | Core GIS analysis — Fuzzy Membership, Fuzzy Overlay, Reclassify, Project Raster |
| ArcGIS Spatial Analyst | Fuzzy logic tools and raster operations |
| ISRIC SoilGrids | Soil property data download |
| AQUASTAT (FAO) | Rainfall data |
| Esri Living Atlas | LULC (10m land cover) |
| 2014 ASTER DEM | Slope and elevation data |
| HTML / CSS / JavaScript | Interactive animated portfolio output |

---

## 📚 References

- Akwa Ibom State Ministry of Economic Development (2013). *Statistical Year Book of Akwa Ibom State of Nigeria*, 7th Edition.
- Akinrinde, E.A. (2006). Soil pH and nutrient availability. [Relevant literature on cassava suitability.]
- Bassey, N.E., Jim, A.A., and Uwem, I.U. (2014). Determinants of Cassava Output among Small Scale Farmers in Nigeria. *Asian Journal of Agricultural Extension, Economics & Sociology*, 3(4): 319–330.
- Briney, A. (2014). Fuzzy Logic in GIS Site Selection. ThoughtCo.
- Ekanem, M.E. (2010). Climate Characteristics: Akwa Ibom State; A Geographical Perspective. University of Uyo.
- Esri (2014). *Fuzzy Membership and Fuzzy Overlay Tools*. ArcGIS Documentation.
- Gary, P., et al. (2010). Fuzzy logic overlay analysis. Esri documentation.
- Julia, et al. (2022). Land suitability model for crop-specific climate and soil conditions. [Research article.]
- Lupia, F. (2012). Crop-land suitability analysis using GIS and remote sensing.
- Martin, T. and Ejike, C. (2018). Cassava rainfall requirements and slope suitability. [Research article.]
- Mathenge, M., Sonneveld, B.G., and Broerse, J.E. (2022). Application of GIS in agriculture. *Sustainability*, 14(16), 9974.
- Mohebbi, A. (2021). Fuzzy gamma operator accuracy in suitability analysis.
- Mujiyo, et al. (2022). Factors suitability rating for cassava cultivation.
- Ohen, S.B., Ene, D.E., and Umeze, G.E. (2014). Resource Use Efficiency of Cassava farmers in Akwa Ibom State. *Journal of Biology, Agriculture and Healthcare*, Vol. 4, No. 2.
- Okoji, M. and Ekanem, M.E. (2010). Agriculture: Akwa Ibom State; A Geographical Perspective. University of Uyo.
- Pierce, F.J. and Clay, D.E. (2007). *GIS Applications in Agriculture*. CRC Press.
- Qiu, et al. (2014). Fuzzy suitability models and predictive accuracy.
- Radocaj, D., et al. (2021). Cropland suitability analysis for sustainable food production. [Research article.]
- Ritung, S., et al. (2007). Land evaluation and land suitability factors. [Research article.]
- Udoh, B.T. (2010). Soils and Land Potential Assessment: Akwa Ibom State; A Geographical Perspective. University of Uyo.
- Ukpong, I.E. (2010). Vegetation and Soil Relationships: Akwa Ibom State; A Geographical Perspective. University of Uyo.
- Vincent, et al. (2022). Fuzzy gamma operator in GIS overlay analysis. [Research article.]
- Weng, Q. (2010). *Remote Sensing and GIS Integration: Theories, Methods, and Applications*. McGraw-Hill. ISBN: 978-0-07-160653-0.

---

<div align="center">

**Sunday Kenneth Shaho** · GIS Analyst Portfolio
*Built with ArcGIS 10.3 · Visualised with HTML/CSS/JS*

</div>
