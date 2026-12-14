# Used Car Listings — Exploratory Data Analysis (EDA)

## Project overview
This project explores a used-car listings dataset before any machine-learning modelling. It uses Python, pandas, NumPy, Matplotlib and Seaborn to inspect data quality, calculate summary statistics, visualize patterns and produce five data-backed insights.

## Dataset and licence
- **Source:** [Kaggle — Used Car Dataset: Ford and Mercedes](https://www.kaggle.com/datasets/adityadesai13/used-car-dataset-ford-and-mercedes)
- **Licence:** CC0 1.0 / Public Domain, as stated on the Kaggle dataset page.
- **Expected records:** More than 1,000 rows.
- **Market:** United Kingdom; prices are in GBP.
- The notebook downloads the dataset using `kagglehub`. If the task-provided `used_car_listings.csv` is available, it uses that file instead.

## Files
- `EDA_Used_Cars.ipynb` — complete EDA notebook.
- `README.md` — project documentation.
- `requirements.txt` — Python dependencies.
- `LICENSE` — MIT licence for the project code (the dataset retains its own CC0 licence).

## Run in Google Colab
1. Download and extract this ZIP file.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload `EDA_Used_Cars.ipynb`.
4. Select **Runtime → Run all**.
5. The first notebook cell installs the required packages. The dataset cell downloads the public Kaggle dataset. If automatic download fails, upload `used_car_listings.csv` when prompted, or download the Kaggle CSV files manually.
6. Review the generated column report, statistics, charts and five computed insights.

## Charts
The notebook creates:
1. Price histogram.
2. Price box plot by fuel type.
3. Listing count by fuel type.
4. Mileage versus price scatter plot.
5. Numeric correlation heatmap.
6. Listing count by transmission.
7. Median price by brand (when the brand column is available).

Each chart has a title, axis labels and a one-line takeaway.

## Analysis safeguards
- Missing values are reported before analysis.
- Invalid/non-positive prices and negative mileage are excluded from relevant plots by converting them to missing values in an analysis copy.
- Correlation is described as association, never as proof of cause.
- Insights are computed from the dataset at runtime; they are not hard-coded.

## Further analysis questions
1. After controlling for vehicle age, brand and fuel type, how strongly is mileage associated with listing price?
2. Are there regional price differences, if location data is available?
3. Which combinations of brand, model, fuel type and transmission have the widest price variation?

## GitHub submission
Create a public GitHub repository, upload the notebook and README (and optionally requirements/license), then include the repository URL in your submission. Alternatively, upload the notebook to Colab and set sharing to **Anyone with the link → Viewer**.
