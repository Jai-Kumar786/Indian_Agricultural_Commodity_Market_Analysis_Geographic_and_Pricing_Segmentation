# Agricultural Market Analysis 

## Overview

This repository contains a comprehensive Jupyter notebook for analyzing Indian agricultural commodity market data, with specific focus on geographic segmentation, pricing dynamics, and financial modeling for agritech solutions.

**Dataset:** 9,185 commodity transactions across 29 states, 1,017 markets, and 199 commodities (July 24, 2019)

---

## File Structure

```
.
├── Agricultural_Market_Analysis.ipynb    # Main analysis notebook (48 cells)
├── data.gov.in-1.csv                    # Raw agricultural commodity data
├── README.md                             # This file
└── Output Files (generated during execution):
    ├── geographic_segmentation.csv
    ├── market_segmentation_by_price.csv
    ├── commodity_analysis.csv
    ├── category_analysis.csv
    ├── profitability_scenarios.csv
    └── revenue_projections_3yr.csv
```

---

## Notebook Sections

### 1. **Setup & Data Loading** (Cells 1-3)
- Import required libraries (pandas, numpy, matplotlib, seaborn)
- Configure display options and visualization settings
- Load CSV file and perform data quality checks
- Inspect data shape, types, and missing values

### 2. **Data Cleaning & Preparation** (Cell 3)
- Convert arrival_date to datetime format
- Ensure price columns are properly typed
- Create derived columns: `price_spread`, `spread_ratio`

### 3. **Geographic Segmentation Analysis** (Cells 4-6)
- **State-level analysis:** Top 15 states by transaction volume
- **District-level analysis:** Top 20 districts by market activity
- **Market infrastructure:** Distribution across 1,017 markets
- **Key metrics:** Geographic concentration, market diversity indices

### 4. **Pricing Structure Analysis** (Cells 8-10)
- **Price statistics:** Distribution, percentiles, quartiles
- **Coefficient of Variation:** 161% indicating high price heterogeneity
- **Market segmentation by price:** Four-tier structure
  - Budget/Staples: 21.9% volume, ₹980 avg
  - Mid-Range: 60.6% volume, ₹2,769 avg
  - Premium: 15.8% volume, ₹7,281 avg
  - Luxury/Exotic: 1.7% volume, ₹25,255 avg
- **Price volatility:** State-wise coefficient of variation analysis

### 5. **Commodity Portfolio Analysis** (Cells 12-13)
- **Top 20 commodities:** Volume-based ranking with price characteristics
- **Commodity categories:** Vegetables, Fruits, Grains, Spices & Specialty
- **Category insights:** Revenue potential and farmer income implications
- **Market opportunities:** Specialty crops offering 2-4x income increase potential

### 6. **Value Chain & Market Segmentation** (Cells 15-16)
- **Regional specialization:** Indo-Gangetic, Southern, Western, Eastern patterns
- **Value chain efficiency:** Price spreads and optimization opportunities
- **Supply chain analysis:** ₹185 Crore annual inefficiency addressable through tech

### 7. **Financial Modeling & Business Equations** (Cells 18-22)
- **Revenue function:** R(x) = 180x - 2,600,000
- **Break-even analysis:** 1,444 farmers required for monthly profitability
- **Development costs:** ₹45 Lakhs over 9-month period
- **3-year projections:** Revenue growth from ₹150K (Year 1) to ₹1.5M (Year 3)
- **Profitability scenarios:** 6 different subscriber levels with profit/loss analysis

### 8. **Key Findings & Recommendations** (Cells 24-26)
- **Executive summary** of critical findings
- **Strategic recommendations** for farmers, value chain, and entrepreneurs
- **Data export** of all analysis datasets to CSV files

---

## How to Use

### Option 1: Local Installation
```bash
# Prerequisites
python 3.7+
jupyter notebook
pandas >= 1.0
numpy >= 1.18
matplotlib >= 3.0
seaborn >= 0.10

# Installation
pip install jupyter pandas numpy matplotlib seaborn

# Run notebook
jupyter notebook Agricultural_Market_Analysis.ipynb
```

### Option 2: Online Platforms
- **Google Colab:** Upload .ipynb file directly
- **Kaggle Notebooks:** Import from local storage
- **Azure Notebooks:** Cloud-based execution

### Option 3: Docker Container
```bash
docker run -p 8888:8888 -v $(pwd):/home/jovyan/work jupyter/datascience-notebook
```

---

## Cell Execution Guide

### Quick Run (All Cells)
```jupyter
Kernel → Restart & Run All (Ctrl+Shift+Enter)
```

### Selective Execution
- Run cells sequentially from top to bottom
- Cell dependencies: Each section builds on previous data transformations
- Time estimate: ~5-10 minutes for complete execution

### Troubleshooting

| Issue | Solution |
|-------|----------|
| Data file not found | Ensure `data.gov.in-1.csv` in same directory |
| Missing libraries | Run: `pip install -r requirements.txt` |
| Memory issues (large dataset) | Reduce chunksize or use CSV filtering |
| Plot not displaying | Add: `%matplotlib inline` in cell |

---

## Output Data Files

### geographic_segmentation.csv
- State-wise analysis with transaction counts, average prices, market diversity
- Use for: Geographic expansion planning, regional marketing strategies

### market_segmentation_by_price.csv
- Four-tier market segments with volume, percentage, avg price, commodity count
- Use for: Pricing strategy development, farmer targeting

### commodity_analysis.csv
- Top 20 commodities ranked by transaction volume
- Use for: Commodity-specific recommendations, supply chain focus

### category_analysis.csv
- Aggregate analysis by commodity category (Vegetables, Fruits, Grains, etc.)
- Use for: Portfolio diversification, category-level insights

### profitability_scenarios.csv
- Break-even analysis at different subscriber levels
- Use for: Business planning, investor presentations

### revenue_projections_3yr.csv
- Year-by-year revenue, cost, and profit/loss projections
- Use for: Financial forecasting, milestone tracking

---

## Key Statistics at a Glance

| Metric | Value |
|--------|-------|
| **Total Transactions** | 9,185 |
| **States Covered** | 29 |
| **Markets** | 1,017 |
| **Commodities** | 199 |
| **Median Price** | ₹2,500 |
| **Mean Price** | ₹3,469 |
| **Coefficient of Variation** | 161% |
| **Top State** | Uttar Pradesh (28.0%) |
| **Mid-Range Segment** | 60.6% volume |
| **Premium Segment** | 17.5% volume |

---

## Business Model Highlights

### Precision Agriculture Analytics Platform

**Target Segments:**
- Tier 1: 2M budget farmers @ ₹50/month
- Tier 2: 2M mid-range farmers @ ₹100/month  
- Tier 3: 500K premium farmers @ ₹300/month

**Revenue Function:**
```
R(x) = 180x - 2,600,000
  Where x = subscriber farmers, 180 = avg revenue per farmer/month
```

**Financial Milestones:**
- Break-Even: 1,444 farmers (12-18 months)
- Year 1: ₹150K revenue (300 customers)
- Year 2: ₹600K revenue (1,000 customers)
- Year 3: ₹1.5M revenue (2,500 customers)

---

## Recommendations Summary

### For Farmers
1. Income Enhancement: Shift to premium crops (2-4x returns)
2. Market Intelligence: Adopt real-time price monitoring
3. Geographic Focus: Specialize in regional strengths

### For Value Chain
1. Supply Chain Optimization: Target ₹200 median price spreads
2. Quality Standardization: Achieve 20-40% premiums
3. Technology Integration: Deploy digital platforms

### For Entrepreneurs
1. Market Entry: Start with mid-range segment (60.6% volume)
2. Geographic Focus: Target UP, Kerala, Punjab initially
3. Differentiation: Build region-specific, multilingual solutions

---

## Advanced Analysis Options

### Additional Analyses (Not in Notebook - User Can Add)
1. Time-series forecasting for seasonal commodities
2. Regression models for price prediction
3. Supply chain network analysis
4. Farmer income impact modeling
5. ROI calculations for agritech adoption

### Integration Opportunities
- Connect with weather data APIs for crop recommendations
- Integrate government price databases for real-time validation
- Link with satellite imagery for yield prediction
- Connect farmer digital wallets for payment integration

---


---

**Last Updated:** December 19, 2025  
**Notebook Version:** 1.0  
**Data Currency:** July 24, 2019 (snapshot date)
