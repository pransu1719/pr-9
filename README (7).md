# Sales Data Analyzer

An object-oriented, menu-driven Python tool (built in a Jupyter Notebook) for loading, exploring, cleaning, analyzing, and visualizing CSV sales datasets.

## 📌 Overview

This project defines a `SalesDataAnalyzer` class that wraps common data analysis workflows into a simple interactive console menu. It's designed as a hands-on demo of **pandas**, **NumPy**, **Matplotlib**, and **Seaborn** working together, without needing to write new code for every dataset.

## ✅ Project Status

- [x] Notebook downloaded successfully (`Untitled1.ipynb`)
- [x] Core `SalesDataAnalyzer` class implemented
- [x] Interactive CLI-style menu working inside the notebook

## ✨ Features

| Menu Option | What it does |
|---|---|
| 1. Load Dataset | Loads a CSV file into a pandas DataFrame |
| 2. Explore Data | View head, tail, column names, dtypes, or `.info()` |
| 3. DataFrame Operations | Convert a column to a NumPy array and preview values |
| 4. Handle Missing Data | View, fill (mean), drop, or replace missing values |
| 5. Descriptive Statistics | Run `.describe()` on the dataset |
| 6. Data Visualization | Bar, Line, Scatter, Pie, Histogram, and Stack plots (Seaborn/Matplotlib) |
| 7. Save Visualization | Save the last generated plot as an image file |
| 8. Exit | Ends the program loop |

## 🛠️ Tech Stack

- Python 3
- pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📂 Project Structure

```
.
├── Untitled1.ipynb   # Main notebook containing the SalesDataAnalyzer class & CLI loop
└── README.md          # Project documentation (this file)
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Run it

1. Launch Jupyter:
   ```bash
   jupyter notebook Untitled1.ipynb
   ```
2. Run the notebook cell to load the class and start the menu.
3. Choose **option 1** and enter the path to your dataset (CSV file) when prompted.
4. Use the numbered menu to explore, clean, analyze, and visualize your data.

## 📊 Dataset

This project is designed to work with any **CSV sales dataset** (e.g. columns such as product, region, date, revenue, quantity). No dataset file is bundled with the notebook — supply your own CSV path when prompted, or add your dataset to this repo and update the path below:

```
data/your_sales_dataset.csv
```

## 📝 Notes

- Missing-value handling supports: viewing missing rows, filling numeric columns with the mean, dropping rows, or replacing with a custom value.
- Visualizations are generated with Seaborn/Matplotlib and can be saved to disk as PNG (or other supported formats) via the **Save Visualization** option.

## 📄 License

Add your preferred license here (e.g. MIT).
