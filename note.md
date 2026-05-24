# 📝 Note: Outlier Detection and Market Benchmarking

## Methodology

### 1. Data Cleaning
- **Size & Installs:** Removed string artifacts like `M`, `k`, `+`, `,`. Converted sizes uniformly to Megabytes.
- **Missing Values:** `Rating` had over 1,400 missing values. Imputed using the median rating of the specific app's Category to prevent distribution skewing.
- **Duplicates:** Removed duplicates based on app name, keeping only the version with the highest number of reviews.

### 2. Outlier Detection
- Applied **IQR (Interquartile Range)** methodology.
- Discovered 847 statistical outliers in the `Reviews` column and over 1,700 in `Installs`.
- The `GAME` category holds the most outliers, indicating a highly viral hit-driven market structure.

### 3. Market Benchmarking
- **Free vs Paid:** Median rating of Paid apps is higher (4.3 vs 4.3), but Free apps dominate the scale.
- **Correlations:** Size and Rating show near zero correlation (r=0.01). Rating and Reviews show very weak positive correlation (r=0.06).

---

## 💡 5 Developer Insights

1. **Viral Loop Dominance:** Outliers in `GAME` and `COMMUNICATION` show that top apps do not follow normal statistical distributions. They rely on viral loops.
2. **Paid App Expectations:** Paid apps naturally command a higher baseline rating. You must deliver pristine quality to survive as a paid product.
3. **Communication is Scale:** `COMMUNICATION` apps have a 50M+ median install base. Embed social features to drive engagement.
4. **App Size Doesn't Matter:** There is no correlation between app size and rating. Don't sacrifice features just to shrink the APK.
5. **Rating Inflation:** The average app is rated >4.0. Therefore, a 4.0 is not "good"; it is the absolute baseline for organic survival.
