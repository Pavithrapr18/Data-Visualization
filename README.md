# Python Data Analysis Assignment 2: Data Visualization

This project analyzes Seaborn's built-in `taxis` dataset and creates visualizations with Pandas, Matplotlib, and Seaborn. The complete assignment solution is in [`assignment2_answers.py`](assignment2_answers.py).

## Requirements

- Python 3
- pandas
- matplotlib
- seaborn

Install the required packages:

```bash
python -m pip install pandas matplotlib seaborn
```

## Run the solution

Run the script from the project directory:

```bash
python assignment2_answers.py
```

Seaborn may need an internet connection the first time it loads the `taxis` dataset. The script creates a `plots/` folder and saves the charts there as PNG files.

## Data preparation

The script reports missing values before and after cleaning. It removes rows missing `pickup` or `fare`, because those fields are essential to the time series. Remaining numeric missing values are filled with each column's median, and remaining categorical missing values are filled with the most frequent value.

## Visualizations

The script creates these ten charts:

1. Line chart of average fare over pickup time, resampled hourly for readability.
2. Bar chart of total fare by pickup borough.
3. Pie chart of trip counts by payment method.
4. Histogram of trip distances.
5. Box plot of tips by pickup borough.
6. Seaborn count plot of trips by pickup borough.
7. Scatter plot of distance versus fare, colored by pickup borough.
8. Heatmap of correlations among distance, fare, tip, tolls, and total.
9. Pair plot of distance, fare, tip, and total, colored by pickup zone. The data is sampled to at most 1,500 rows to keep the chart manageable.
10. Violin plot of fare by payment method.

## Project files

```text
.
├── assignment2_answers.py
└── README.md
```

## Notes

- Chart image files are written to `plots/` when the script runs.
- The source dataset is loaded with `seaborn.load_dataset("taxis")` rather than stored in this repository.
