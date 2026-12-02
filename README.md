# Lumea · Data Analysis Dashboard

> *Your data, in the spotlight.*

**Lumea** is an exploratory data analysis (EDA) dashboard contained in **a single HTML file**. Import a CSV and Lumea detects column types, computes statistics, generates charts and writes an automatic interpretation. **No server, no installation, no data sent over the Internet: everything stays in your browser.**

## Features

| Section | What Lumea does |
|---|---|
| **Import** | `.csv`, `.txt` and `.tsv` files (parsed with Papa Parse) |
| **Key indicators** | KPIs computed automatically from the dataset |
| **Interactive filters** | Multiple combinable filters, applied to all charts, tables and the interpretation |
| **Data quality** | Per-column overview, outlier detection (1.5×IQR rule and Z-score \|z\| > 3) |
| **Statistical summary** | Descriptive statistics for numeric variables |
| **Target variable** | Target distribution (bar or pie chart) with class imbalance warning |
| **Univariate analysis** | Distribution of any variable |
| **Bivariate analysis** | Relationship between each variable and the target |
| **Comparison charts** | Up to 5 custom charts (category X, measure Y, aggregation, chart type) |
| **Time evolution** | Time series on detected date columns |
| **Box plots** | Box plots, with optional grouping by category |
| **Scatter plot** | Two numeric variables, coloring by target, Pearson correlation coefficient with commentary |
| **Correlation matrix** | Overview of correlations between numeric variables |
| **Automatic interpretation** | Generated text: quality, target, most related variables, relationships between variables |
| **Conclusion and recommendations** | Summary, recommendations and next steps (e.g. supervised models to compare) |

### Usability

- **Customization**: 12 color palettes (ocean, forest, sunset, violet, rose, noir, teal, amber, crimson, sky, lime, coffee) and 2 logo variants (blue or black).
- **Light / dark theme**: automatic, based on system preferences.
- **Notes**: can be written in the report and are stored locally in the browser ("Clear my notes" button).
- **Print / PDF export**: with a dedicated layout.
- **HTML report export**: standalone file (`rapport-analyse.html`).
- **Demo data**: built-in sample (400 simulated rows) to try it without a file.

## Quick start

1. Download `dashboard-lumea.html` (or clone the repository).
2. Open the file in a modern browser (Chrome, Firefox, Edge, Safari).
3. Click **Demo data**, or import your own CSV file.

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
# Simply open dashboard-lumea.html in your browser
```

No `npm install`, no build step and no Internet connection required.

## Expected data format

- A text file with **one header row** (column names), then one row per observation.
- Common separators (comma, semicolon, tab) are handled by the parser.
- Date, numeric and categorical columns are detected automatically.
- A **target variable** (e.g. `y`: yes/no) can be selected for supervised analyses.

Example (demo dataset):

```csv
date,age,job,balance,duration,campaign,y
2024-03-14,42,cadre,1250,310,2,yes
2024-07-02,31,employé,430,95,1,no
```

## Privacy

Processing is **entirely local**: the file is read and analyzed in your browser and is never sent to a server. Only preferences (palette, logo) and notes are stored in your browser's `localStorage`.

## Technologies

- Vanilla HTML, CSS and JavaScript in a single file
- [Chart.js](https://www.chartjs.org/) v4.4.1 for charts
- [Papa Parse](https://www.papaparse.com/) v5.4.1 for CSV parsing

Both libraries are **embedded in the file**, so the app works offline.

## Limitations

- The automatic interpretation is an **exploration aid**, not a full statistical analysis: always double-check the conclusions.
- Very large files depend on browser memory (the scatter plot is sampled beyond 2,000 points).
- Pearson correlation only measures linear relationships and does not imply causation.

## Roadmap

- Comparison of supervised models (logistic regression, Random Forest, XGBoost)
- Chart export as images
- Excel file support

## Contributing

Suggestions and pull requests are welcome:

1. Fork the repository
2. Create a branch (`git checkout -b my-feature`)
3. Commit your changes (`git commit -m "Add my feature"`)
4. Push the branch and open a Pull Request

## License

To be specified (for example [MIT](https://choosealicense.com/licenses/mit/)). Chart.js and Papa Parse are distributed under the MIT license.
