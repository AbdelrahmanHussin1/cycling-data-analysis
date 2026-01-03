# Cycling Data Analysis

Python-based data analysis project that extracts, cleans, analyzes, and visualizes cycling competition data from PDF files using Jupyter Notebook.

## Project Overview
This project focuses on analyzing cycling performance data extracted from PDF documents.  
The workflow includes:

- Uploading and reading PDF files
- Parsing semi-structured text using regular expressions
- Cleaning and transforming data into a structured DataFrame
- Performing descriptive statistics
- Visualizing performance distributions
- Conducting statistical hypothesis testing (ANOVA and post-hoc tests)

The analysis examines how **rider classes** and **stage classes** affect performance points.

---

## Data Source
- PDF files containing cycling statistics
- Data is extracted using `pdfplumber`
- Text parsing handled with regular expressions to manage quoted strings and numeric fields

---

## Technologies & Libraries
- Python
- Jupyter Notebook / Google Colab
- pdfplumber
- pandas
- numpy
- scipy
- matplotlib
- seaborn
- re (regular expressions)

---

## Data Processing Steps
1. Upload PDF files in Google Colab
2. Extract text from all PDF pages
3. Parse rows using regex to handle:
   - Quoted multi-word strings
   - Unquoted numeric values
4. Create a structured DataFrame with columns:
   - Rider
   - RiderClass
   - Stage
   - Points
   - StageClass
5. Clean data and convert numeric fields
6. Remove invalid or missing values

---

## Analysis Performed
### Descriptive Statistics
- Summary statistics by rider class
- Summary statistics by stage class
- Combined analysis by rider class and stage class

### Visualizations
- Boxplots (Rider Class vs Points)
- Boxplots (Stage Class vs Points)
- Violin plots
- Bar charts of mean points
- Heatmap of mean points by rider and stage class

### Hypothesis Testing
- One-way ANOVA to test differences in mean points between rider classes
- Post-hoc pairwise t-tests with Bonferroni correction (when ANOVA is significant)

---

## Key Statistical Methods
- Descriptive statistics (mean, median, quartiles, standard deviation)
- One-way ANOVA
- Independent t-tests
- Bonferroni correction for multiple comparisons

---

## Files
- `Cycling_Analysis.ipynb` — Main notebook containing the full analysis

---

## How to Run
1. Clone the repository
2. Open the notebook using Jupyter Notebook or Google Colab
3. Upload the required PDF file when prompted
4. Run cells sequentially

---

## Author
**Abdelrahman Hussin**

---

## Notes
- The notebook is designed to run in Google Colab
- PDF formatting differences may require small adjustments to the regex parsing logic
