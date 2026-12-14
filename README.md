# Data Cleaning with Python and Pandas

I cleaned three datasets to answer practical reporting questions. Can we count orders without double-counting transactions? Which customer records have a phone number after cleaning? Which skills appear in job postings that mention Data Analyst in the title?

**Start with [Customer orders](customer-orders.ipynb).** I found 1,000 exact duplicate rows in a 51,000-row file. Removing them reduced the row count by 1.96% before any sales analysis.

## Projects at a glance

| Notebook | Business question | Result from the original notebook |
|---|---|---|
| [Customer orders](customer-orders.ipynb) | How reliable are the inputs to a sales report? | 50,000 rows after deduplication, with three new date fields |
| [Customer call list](customer-calls.ipynb) | How many records remain after removing duplicates and blank phone numbers? | 21 original rows → 20 unique rows → 13 with a nonblank phone field |
| [Job postings](job-postings.ipynb) | How does the skill mix for Data Analyst titles compare with all listings? | Two top-ten charts and a skill word cloud in the original analysis |

Figures come from saved notebook outputs. The published copies omit raw data and embedded outputs, including customer contact details. The chart code is included.

## 1. Customer orders

### Business problem

A sales dashboard can count the same transaction twice or split one market across several country labels. I profiled the order file before grouping records for reporting.

### Method and results

- Checked all 12 input columns for missing values. Category was blank in 3,052 of 51,000 rows (5.98%) before deduplication.
- Inspected matching rows and removed exact duplicates. The 50,000 remaining rows may still include repeated order IDs.
- Standardized country, category and status labels. For example, I grouped US and USA under United States.
- Converted price strings to numbers and parsed order dates to derive year, month and day of week. The final table had 15 columns.

**Reporting recommendation**  
Flag amounts filled with the median before calculating revenue. Preserve the original currency before stripping symbols, and check unmapped return flags before treating them as false. These choices can change sales totals and return rates.

## 2. Customer call list

### Business problem

A customer service team needs a consistent way to review duplicate contacts, missing phone numbers and requests to opt out.

### Method and results

I removed one duplicate, stripped stray punctuation from surnames, formatted phone numbers, split addresses into street, state and ZIP code, and standardized contact preferences to Y and N. Filtering out blank phone fields removed seven more rows.

**Reporting recommendation**  
Treat the 13 remaining rows as a review list. The notebook keeps opt-outs in the table. Before outreach, exclude do-not-contact records, resolve missing preferences and validate phone numbers.

## 3. Job postings

### Business problem

A job seeker comparing roles needs to count individual skills even when a posting lists several in one field.

### Method and results

I split location text, explored salary ranges and created a separate indicator for each listed skill. This step lets me count the postings that mention each skill.

```python
skills_split = df['Skills'].str.get_dummies(sep=',')
```

### Original notebook charts

Of the 750 postings in `Raw_Dataset.csv`, 12 contained “Data Analyst” in the job title. The charts show the initial counts before I standardized the skill labels. The notebook starts counting at the `AI` column, so it can skip labels that sort before it, including those with leading spaces.

**All 750 postings**

![Original skill counts across all postings, with TensorFlow showing the longest bar.](images/skills-all-postings.webp)

**12 postings with Data Analyst in the title**

![Original counts for Data Analyst postings, with Azure, machine learning, R and TensorFlow each appearing twice.](images/skills-data-analyst.webp)

The original chart counts R in two postings. After cleaning the labels and checking every skill column, I found it in seven. This difference shows how inconsistent formatting can change a ranking.

**Separate validation against the original CSV**  
I split all skill labels on commas, trimmed spaces, standardized capitalization and counted each skill once per posting. Among those 12 postings, 7 mentioned R, 6 mentioned machine learning, 4 mentioned SQL and 4 mentioned Azure. The notebook charts still use the original counting method. This small sample cannot establish broader hiring trends.

**Reporting recommendation**  
Compare the percentage of postings mentioning each skill within each group. Check for extra spaces and spelling variants before ranking. The original salary code replaces K with 100, which misstates amounts. Salary comparisons are excluded pending correction.

## Tools and workflow

I used **Python, pandas and NumPy** in Jupyter, profiling reports for exploration, regular expressions for text cleaning, and Matplotlib and WordCloud for visualization.

The three notebooks follow a common process. Inspect the source, identify quality issues, apply field-specific rules, then review what the remaining records can support.

## Datasets and access

| Input | Rows | Columns | Source and availability |
|---|---:|---:|---|
| Customer Call List.xlsx | 21 | 8 | [Download from Alex The Analyst’s Pandas series](https://github.com/AlexTheAnalyst/PandasYouTubeSeries/blob/main/Customer%20Call%20List.xlsx). The workbook used here matches this file exactly. |
| messy_customer_orders.csv | 51,000 | 12 | Synthetic practice dataset created by **Karina Data Scientist** using ChatGPT. |
| Raw_Dataset.csv | 750 | 7 | [Data Scientist Job Roles in UK](https://www.kaggle.com/datasets/emreksz/data-scientist-job-roles-in-uk) by [emreksz](https://www.kaggle.com/emreksz) on Kaggle. |

Download the call list workbook and the job listings from the links above. Extract the Kaggle download and place `Raw_Dataset.csv` in `data/`. The customer orders CSV is not included in this repository. To reproduce the results, save a copy of Karina’s dataset as `data/messy_customer_orders.csv`.

## How to run

1. Clone this repository and open its root folder. Use a separate Python environment for each profiling notebook because they install different packages.
2. Install the base packages and launch Jupyter.

```bash
python -m pip install jupyter pandas numpy openpyxl matplotlib wordcloud
jupyter notebook
```

3. Create a local `data/` folder alongside the notebooks. Supply the matching input file below. The original datasets are not distributed here.

| Notebook | Local input | Main fields used |
|---|---|---|
| Customer orders | `data/messy_customer_orders.csv` | customer_id, quantity, unit_price, total_amount, category, status, country, order_date, is_returned |
| Customer calls | `data/Customer Call List.xlsx` | Last_Name, Phone_Number, Address, Do_Not_Contact, Not_Useful_Column |
| Job postings | `data/Raw_Dataset.csv` | Job Title, Location, Salary, Skills |

4. For job profiling, install `ydata-profiling` and `ipywidgets` before running the notebook. The orders notebook installs `fg-data-profiling`. Review the installation cells before running. Run each notebook from the top and keep generated reports local.

## Next steps

- Add checks for duplicate business keys and reconcile order totals against quantity and unit price.
- Track contact eligibility separately from phone availability.
- Test salary parsing against known hourly and annual examples, then compare skill frequencies as percentages.

## Key takeaway

A cleaning rule changes what a report can claim. Removing exact duplicates gives a more reliable row count. A nonblank phone field still needs a preference check. Turning skills into indicators makes it possible to compare listings even when several skills share one cell.
