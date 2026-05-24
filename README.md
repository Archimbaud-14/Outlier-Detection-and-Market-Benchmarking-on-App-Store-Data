# 📱 Outlier Detection & Market Benchmarking on App Store Data

> Perform a robust data cleaning pipeline on real-world messy data, detect statistical outliers, and benchmark app performance across the market.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.3-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Level](https://img.shields.io/badge/Level-Advanced-red)

## 📊 Dataset
| Property | Detail |
|----------|--------|
| **Source** | Google Play Store Data |
| **Size** | ~10.8K rows, 13 columns |
| **State** | Dirty (String artifacts, missing values, duplicates) |

## 📁 Structure
```
├── 📓 App_Store_Analysis.ipynb
├── 📝 note.md · 📄 README.md
├── 📂 database/                             # CSV dataset
├── 🖼️ chart1_review_outliers.png            # Log-scale Boxplot of Reviews
├── 🖼️ chart2_free_paid_rating.png           # Rating distribution Free vs Paid
├── 🖼️ chart3_median_installs.png            # Top Categories by Installs
└── 🖼️ chart4_rating_distribution.png        # Before/After imputation shift
```

## 🔍 Key Results
| Metric | Value |
|--------|-------|
| 🧹 Deduplicated Apps | ~1.1K rows removed |
| 🚨 Outliers Detected | 847 (Reviews), 1700+ (Installs) |
| 👑 Top Scale Category | COMMUNICATION (50M+ median installs) |
| 📈 Rating vs Size Corr | r = 0.01 (No correlation) |

## ✅ Deliverables
- [x] Complex data cleaning (regex, string manipulation)
- [x] Category-specific median imputation
- [x] IQR Outlier Detection
- [x] Market benchmarking aggregations
- [x] 5 Data-driven developer insights
- [x] 4 clean visualizations
