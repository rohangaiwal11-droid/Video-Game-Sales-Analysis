# 🎮 Video Game Sales Analysis

### Exploring Global Sales, Genre Trends, Gaming Platforms & Regional Performance Using Python and Tableau

## 📌 Project Overview

The video game industry has grown significantly, with thousands of games released across different platforms and markets. Understanding which games perform well, which genres attract more sales, and how gaming preferences differ across regions can provide valuable business insights.

In this project, I analysed the **VGChartz 2024 Video Game Sales Dataset** to explore global video game sales, identify popular titles, compare gaming platforms, and understand regional sales patterns.

I used **Python** for data cleaning, preparation, and exploratory data analysis (EDA). I also created an interactive **Tableau dashboard** to present the analysis through visualizations.

The main goal was to turn raw data into meaningful insights and make the results easier to understand through data visualization.

---

## 🎯 Project Objectives

The analysis focuses on answering the following business questions:

1. Which video game titles have the highest worldwide sales?
2. Which years recorded the highest reported game sales?
3. Do certain gaming platforms perform better in particular genres?
4. Which games perform differently across regional markets?
5. Which genres and gaming platforms contribute more to reported sales?

---

## 📂 Dataset Information

**Dataset:** VGChartz 2024 Video Game Sales Dataset

The original dataset contains:

- **64,016 records**
- **14 columns**

### Important Dataset Columns

| Column | Description |
|---|---|
| Title | Name of the video game |
| Console | Gaming platform |
| Genre | Category of the game |
| Publisher | Company publishing the game |
| Developer | Company developing the game |
| Critic Score | Review score from critics |
| Total Sales | Reported worldwide sales |
| NA Sales | Sales in North America |
| JP Sales | Sales in Japan |
| PAL Sales | Sales in PAL regions |
| Other Sales | Sales in other regions |
| Release Date | Game release date |

Sales figures are expressed in millions of copies according to the dataset documentation.

---

## 🛠️ Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualizations |
| Tableau | Interactive dashboard development |
| Jupyter Notebook | Writing and executing Python code |
| GitHub | Project version control and portfolio |

---

## 🔍 Project Workflow

### 1. Data Loading and Understanding

- Imported the dataset using Pandas.
- Examined the dataset structure and dimensions.
- Checked column names and data types.
- Reviewed numerical and categorical information.

### 2. Data Cleaning and Preparation

- Checked missing values across columns.
- Identified duplicate records.
- Converted release dates into a proper datetime format.
- Extracted the release year for time-based analysis.
- Reviewed missing sales information carefully.
- Prepared the dataset for exploratory analysis.

The original dataset contained no duplicate rows, but several columns had missing values. Unknown sales values were not automatically treated as zero.

### 3. Exploratory Data Analysis (EDA)

I performed several analyses to understand the sales data.

**Top 10 Best-Selling Games**

Identified the highest-selling game titles by combining reported sales across their console releases.

**Global Sales by Genre**

Compared different gaming genres to understand their contribution to reported worldwide sales.

**Regional Sales Analysis**

Examined sales across North America, Japan, PAL regions, and other markets.

**Game Releases by Year**

Analysed the number of game releases over time and explored reported sales by release year.

**Top Gaming Platforms**

Compared gaming platforms based on their reported sales totals.

**Sales Distribution**

Used histograms to understand how sales values are distributed across games.

**Correlation Analysis**

Created a correlation heatmap to explore relationships between numerical sales variables.

---

## 📊 Tableau Dashboard

I developed a Tableau dashboard to present the important findings in a simple and visual format.

### Dashboard Title

**VIDEO GAME SALES ANALYSIS**

*Global Sales | Genre Trends | Regional Performance*

### Dashboard Components

1. **Top 10 Best-Selling Games** – Displays the leading game titles based on reported worldwide sales.
2. **Sales by Release Year** – Shows how reported sales vary across release years.
3. **Console vs Genre** – Compares reported sales across gaming platforms and genres.
4. **Regional Sales Analysis** – Compares sales performance across geographical markets.

### Key Performance Indicators (KPIs)

The dashboard also includes KPI worksheets for:

- Global Sales
- Total Unique Games
- Total Gaming Platforms

The global sales KPI displays approximately **6,606 million copies** in the dataset.

---

## 💡 Business Insights and Observations

The analysis helps explore several important market patterns:

- A relatively small group of game titles accounts for a substantial share of reported sales.
- Different genres show different levels of sales performance.
- Gaming platforms have varying sales patterns across genres.
- Regional markets show differences in reported game sales.
- Sales patterns and game release activity vary across different years.

These observations can help businesses investigate market opportunities, understand regional preferences, and evaluate platform-level performance.

---

## 📈 Business Recommendations

Based on the analysis, businesses in the gaming industry could consider:

**1. Genre-Based Strategy**

Study genres with strong reported sales to better understand market demand and customer preferences.

**2. Regional Marketing**

Use regional sales patterns to plan marketing campaigns for different geographical markets.

**3. Platform Performance**

Compare platform-level and genre-level performance when evaluating opportunities for game releases.

**4. Historical Trend Analysis**

Study historical release and sales patterns while considering dataset coverage and missing information.

**5. Further Customer Research**

Combine sales information with player engagement, customer demographics, pricing, and marketing data for deeper insights.

---

## ⚠️ Limitations

A few limitations should be considered when interpreting the results:

- The dataset contains missing values in several columns.
- Sales figures are not available for every game and region.
- The dataset may not represent every game released in the industry.
- Sales grouped by release year should not be interpreted as complete annual industry revenue.
- Raw console and genre sales totals alone do not prove genre specialization.
- Regional comparisons may be affected by missing data and the way game titles are grouped.

These limitations are important for making fair and accurate conclusions.

---

## 📁 Project Structure

```text
Video-Game-Sales-Analysis/
│
├── README.md
│
├── Video_Game_Sales_Analysis.ipynb
│
├── Video_Game_Sales_Analysis.twbx
│
├── dataset/
│   └── vgchartz-2024.csv
│
└── report/
    └── Video_Game_Sales_Analysis_Report.pdf
```

*Note: The folder structure above is a suggested structure. Include only the files and folders that are actually present in your repository.*

---

## 🚀 How to Explore This Project

1. Clone or download this repository.
2. Open the Python notebook using Jupyter Notebook or Google Colab.
3. Install the required Python libraries.
4. Load the dataset.
5. Run the notebook cells to explore the analysis.
6. Open the packaged Tableau workbook (`.twbx`) using Tableau Desktop or Tableau Reader.

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

---

## 📚 Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Python Programming
- Pandas and NumPy
- Data Visualization
- Matplotlib and Seaborn
- Tableau Dashboard Development
- Business Analysis
- Data Interpretation
- Analytical Thinking

---

## 👨‍💻 About This Project

This project was developed as part of my practical learning journey in Data Analytics.

Working on this project helped me understand how to work
