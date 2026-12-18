# 🏠 Bina.az Real Estate Market – Exploratory Data Analysis

An exploratory data analysis project focused on understanding the Azerbaijani real estate market using property listing data from Bina.az.

## 📌 Project Overview

This project explores real estate listings to identify patterns, distributions, and relationships between different property characteristics.

Using Python, the analysis examines property prices, areas, room counts, floor information, and other listing attributes to better understand the structure of the real estate market.

The project focuses on data exploration, data quality assessment, feature engineering, statistical analysis, outlier detection, and visualization.

## 🎯 Objectives

- Explore and understand real estate listing data.
- Examine property prices and their distributions.
- Analyze relationships between property characteristics.
- Identify missing values and duplicate records.
- Create meaningful features for deeper analysis.
- Detect and investigate potential outliers.
- Present analytical findings through visualizations.

## 📊 Dataset Overview

The dataset used in this project contains:

| Attribute | Description |
|---|---|
| Total Records | 100,775 |
| Total Features | 51 |
| Data Domain | Real Estate |
| Market | Azerbaijan |
| Main Focus | Property Listings |

The dataset includes various property characteristics, such as:

- Property prices
- Locations and addresses
- Property areas
- Number of rooms
- Current and total building floors
- Property conditions
- Additional listing attributes

## 🛠️ Technologies & Libraries

The project was developed using Python and the following libraries:

| Technology | Purpose |
|---|---|
| Python | Programming and analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive analysis environment |

## 🔍 Analysis Workflow

### 1. Data Understanding & Inspection

- Examined dataset dimensions and structure.
- Reviewed column names and data types.
- Generated descriptive statistics.
- Investigated missing values.
- Checked duplicate records.

### 2. Data Quality Assessment & Preprocessing

- Analyzed missing data across different columns.
- Examined numerical and categorical features.
- Processed relevant property attributes.
- Prepared data for further analysis.

### 3. Feature Engineering

Created additional features to extract more meaningful information from the original dataset:

| Feature | Description |
|---|---|
| `Current_Floor` | Current floor of the property |
| `Total_Floors` | Total number of floors in the building |
| `Area_m2` | Property area converted into square meters |
| `Price_per_Room` | Price relative to the number of rooms |
| `Floor_Ratio` | Ratio of the current floor to total floors |
| `Area_per_Room` | Average area per room |

These features provide additional perspectives for examining property characteristics and their relationships.

### 4. Outlier Detection

Applied the Interquartile Range (IQR) method to investigate potential outliers in numerical variables.

The analysis included:

- Identifying extreme values.
- Examining outlier distributions.
- Calculating outlier counts and percentages.
- Using boxplots to visualize unusual observations.

### 5. Exploratory Data Analysis & Visualization

Used Matplotlib and Seaborn to explore different aspects of the real estate market.

The visualization process included:

- Property price distributions.
- Log-transformed price distributions.
- Property area distributions.
- Listings by number of rooms.
- Numerical feature relationships.
- Correlation heatmaps.

## 📈 Key Areas of Investigation

The analysis focuses on answering questions such as:

- How are property prices distributed?
- Which room categories are most represented in the dataset?
- How does property area vary across listings?
- What relationships exist between price and property characteristics?
- How are properties distributed across different floors?
- Which numerical variables contain potential outliers?
- What correlations can be observed between numerical features?

## 📂 Repository Structure

```text
binaaz-real-estate-eda/
│
├── binaaz.ipynb
│   └── Main Jupyter Notebook containing the
│       complete exploratory data analysis.
│
├── vizuallasdirma (2).docx
│   └── Supporting visualization document.
│
└── README.md
    └── Project documentation.
```

## 🚀 Getting Started

### Prerequisites

Make sure Python and Jupyter Notebook are installed on your system.

### 1. Clone the Repository

```bash
git clone https://github.com/lemanqurbanova/binaaz-real-estate-eda.git
```

### 2. Navigate to the Project Directory

```bash
cd binaaz-real-estate-eda
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Prepare the Dataset

The dataset is not included in this repository.

Obtain the dataset used in the analysis and update the dataset file path in the notebook according to your local environment.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `binaaz.ipynb` and execute the cells to explore the analysis.

## 🌱 Future Improvements

Potential directions for extending this project include:

- Developing an interactive real estate dashboard.
- Performing geographical analysis of property listings.
- Investigating regional property price differences.
- Applying statistical methods for deeper market insights.
- Building machine learning models for property price prediction.

## 📝 Project Documentation

The Jupyter Notebook explanations and analysis comments are primarily written in Azerbaijani.

This README is written in English to make the project accessible to a wider international audience.

## 👩‍💻 Author

**Ləman Qurbanova**

- GitHub: [@lemanqurbanova](https://github.com/lemanqurbanova)

---

*This project was developed as a practical application of Python-based data analysis and exploratory data analysis techniques.*
