# 🧹 Layoffs Data Cleaning — SQL Project

A complete end-to-end data cleaning project in **MySQL** on a real-world dataset of global tech layoffs (2,361 records). The goal was to transform a messy raw dataset into a clean, analysis-ready table by systematically handling duplicates, inconsistencies, nulls, and irrelevant data.

---

## 📁 Project Files

| File | Description |
|------|-------------|
| `layoffs.csv` | Raw dataset — original, uncleaned data |
| `Data_Cleaning_Using_SQL.sql` | Full SQL script with all 4 cleaning stages |

---

## 📊 Dataset Overview

The dataset contains information about tech company layoffs from around the world.

| Column | Description |
|--------|-------------|
| `company` | Name of the company |
| `location` | City of the company |
| `industry` | Industry sector |
| `total_laid_off` | Number of employees laid off |
| `percentage_laid_off` | Percentage of workforce laid off |
| `date` | Date of layoff announcement |
| `stage` | Funding stage of the company |
| `country` | Country of the company |
| `funds_raised_millions` | Total funds raised (in millions USD) |

- **Total records (raw):** 2,361 rows
- **Tool used:** MySQL
- **Techniques:** CTEs, Window Functions, JOINs, STR_TO_DATE, TRIM, ALTER TABLE

---

## 🔧 Data Cleaning Process

The cleaning was done in **4 structured stages**:

### Stage 1 — Remove Duplicates

- Created a **staging table** (`layoffs_staging`) to preserve the original raw data
- Used `ROW_NUMBER()` with `PARTITION BY` across all 9 columns to identify exact duplicate rows
- Initially tested with fewer columns (found false positives like Oda), then refined the partition to use all columns for accuracy
- Created a second staging table (`layoffs_staging2`) with the `row_num` column added, then deleted all rows where `row_num > 1`

```sql
CREATE TABLE layoffs_staging2 AS
SELECT *,
       ROW_NUMBER() OVER (
           PARTITION BY company, location, industry, total_laid_off,
                        percentage_laid_off, `date`, stage, country, funds_raised_millions
           ORDER BY company
       ) AS row_num
FROM layoffs_staging;

DELETE FROM layoffs_staging2
WHERE row_num > 1;
```

---

### Stage 2 — Standardize Data

Fixed four separate standardization issues:

**i. Blank industry values → NULL, then back-filled using self-join**
```sql
UPDATE layoffs_staging2
SET industry = NULL
WHERE industry = '';

UPDATE layoffs_staging2 t1
JOIN layoffs_staging2 t2 ON t1.company = t2.company
SET t1.industry = t2.industry
WHERE t1.industry IS NULL AND t2.industry IS NOT NULL;
```

**ii. Unified inconsistent Crypto industry labels**
```sql
UPDATE layoffs_staging2
SET industry = 'Crypto'
WHERE industry IN ('Crypto Currency', 'CryptoCurrency');
```

**iii. Removed trailing period from country names**
```sql
UPDATE layoffs_staging2
SET country = TRIM(TRAILING '.' FROM country);
-- Fixed: "United States." → "United States"
```

**iv. Converted date strings to proper DATE type**
```sql
UPDATE layoffs_staging2
SET `date` = STR_TO_DATE(`date`, '%m/%d/%Y');

ALTER TABLE layoffs_staging2
MODIFY COLUMN `date` DATE;
```

---

### Stage 3 — Handle NULL Values

- Reviewed NULLs in `total_laid_off`, `percentage_laid_off`, and `funds_raised_millions`
- Decided to **retain** these NULLs intentionally — replacing with 0 or estimates would skew aggregations during EDA
- Only NULLs that could be reliably back-filled (industry) were handled in Stage 2

---

### Stage 4 — Remove Irrelevant Rows & Columns

- Deleted rows where **both** `total_laid_off` and `percentage_laid_off` were NULL — these records carry no analytical value
- Dropped the helper `row_num` column after deduplication was complete

```sql
DELETE FROM layoffs_staging2
WHERE total_laid_off IS NULL
AND percentage_laid_off IS NULL;

ALTER TABLE layoffs_staging2
DROP COLUMN row_num;
```

---

## ✅ Cleaning Summary

| Issue | Action Taken |
|-------|-------------|
| Duplicate rows | Removed using `ROW_NUMBER()` + `PARTITION BY` |
| Blank industry values | Converted to NULL, back-filled via self-join |
| Inconsistent industry labels (Crypto) | Unified to single value |
| Trailing punctuation in country names | Removed with `TRIM(TRAILING)` |
| Date stored as text | Converted to `DATE` type via `STR_TO_DATE()` |
| Rows with no layoff data | Deleted where both key columns were NULL |
| Helper column | Dropped after use |

---

## 💡 Key SQL Concepts Used

- `ROW_NUMBER()` with `PARTITION BY` — for duplicate detection
- CTEs (`WITH` clause) — for readable, modular query logic
- Self `JOIN` — for back-filling NULL values from matching rows
- `STR_TO_DATE()` — for type conversion of date strings
- `TRIM(TRAILING)` — for removing trailing characters
- `ALTER TABLE` / `MODIFY COLUMN` — for schema changes
- Staging tables — to safely preserve raw data throughout cleaning

---

## 🚀 How to Run

1. Import `layoffs.csv` into MySQL as a table named `layoffs`
2. Run `Data_Cleaning_Using_SQL.sql` in MySQL Workbench or any MySQL client
3. The final clean table is `layoffs_staging2`

```sql
-- Preview the final clean dataset
SELECT * FROM layoffs_staging2;
```

---

## 👤 Author

**Rahul Jaiswar**  
Data Analyst | Python • SQL • Power BI  
📧 rjaiswar257@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/rahul-jaiswar-755961364/) • [Portfolio](https://rahul-jaiswar.onrender.com/)
