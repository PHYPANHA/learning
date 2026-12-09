# Pandas NOTES
### Exam & Interview Prep

---

## Table of Contents
1. [Introduction to Pandas](#1-introduction-to-pandas)
2. [Series](#2-series)
3. [DataFrame Basics](#3-dataframe-basics)
4. [Reading and Writing Data](#4-reading-and-writing-data)
5. [Selecting Data](#5-selecting-data)
6. [Adding, Changing and Sorting](#6-adding-changing-and-sorting)
7. [Missing Values in Brief](#7-missing-values-in-brief)
8. [GroupBy and Aggregation](#8-groupby-and-aggregation)
9. [Combining Data](#9-combining-data)
10. [Useful Methods](#10-useful-methods)
11. [Pivot Tables and Crosstab](#11-pivot-tables-and-crosstab)
12. [Quick Plotting with Pandas](#12-quick-plotting-with-pandas)
13. [Case Study: Analysing Student Results](#13-case-study-analysing-student-results)
14. [Common Beginner Mistakes](#14-common-beginner-mistakes)
15. [Ten Practice Questions with Answers](#15-ten-practice-questions-with-answers)
16. [Quick Revision Cheat Sheet](#16-quick-revision-cheat-sheet)
17. [Interview-Style Quick Questions](#17-interview-style-quick-questions)

---

## 1. Introduction to Pandas

Pandas is a Python library for working with labelled, tabular data. It provides easy tools to load, inspect, select, transform and combine data.

A dataset is often stored as rows and columns. Pandas gives names and labels to these parts, so you can work with data without writing a loop for every small task.

### → Why use Pandas?
* **Readable:** column names make operations easy to understand.
* **Practical:** read and write common formats such as CSV and JSON.
* **Flexible:** filter rows, calculate new columns and summarize groups.
* **Connected:** combine tables and prepare data for charts or later analysis.

> **A Series is one labelled column; a DataFrame is a table of columns.**

### → First import and dataset

We will use one fictional Student Results table throughout these notes. It has the same six columns on every page. The table contains one repeated row and two missing cells.

```python
import pandas as pd
import numpy as np
print("pandas:", pd.__version__)
student_data = {
    "student_id": [101,102,103,104,105,106,107,108,109,109],
    "name": ["Asha","Bilal","Cara","Danish","Esha",
             "Faraz","Gia","Hamza","Iman","Iman"],
    "department":
      ["CS","CS","IT","IT","DS","DS","CS","IT","DS","DS"],
    "semester": [1,1,1,2,2,2,3,3,3,3],
    "marks": [88,72,91,65,78,np.nan,84,59,93,93],
    "attendance": [95,88,98,80,90,85,np.nan,76,99,99]
}
students = pd.DataFrame(student_data)
print(students.head(3).to_string(index=False))
```

> **Run this setup cell first. Later examples reuse students, pd and np.**

**OUTPUT :-**
```text
pandas: 2.2.3
 student_id name department semester marks attendance
        101 Asha         CS        1  88.0       95.0
        102 Bilal        CS        1  72.0       88.0
        103 Cara         IT        1  91.0       98.0
```

*Use it when:* you need a clear, repeatable way to explore data in Python.

### Pandas Data: Series and DataFrame

#### → Two basic objects

A Series stores one labelled sequence. A DataFrame stores multiple Series side by side, sharing a row index. Think of a Series as one column and a DataFrame as the complete results table.

`Series one column` → `DataFrame many columns`

*Figure: One column can be viewed as a Series inside a DataFrame.*

| student_id | name | department | marks |
| :--- | :--- | :--- | :--- |
| 101 | Asha | CS | 88 |
| 102 | Bilal | CS | 72 |
| 103 | Cara | IT | 91 |

The running table also contains semester and attendance. Missing values are represented by NaN. A duplicate is a row that repeats an existing row.

#### → Check the starting data

```python
print(students.shape)
print(students.head(3).to_string(index=False))
```

**OUTPUT :-**
```text
(10, 6)
 student_id name department semester marks attendance
        101 Asha         CS        1  88.0       95.0
        102 Bilal        CS        1  72.0       88.0
        103 Cara         IT        1  91.0       98.0
```

**Exam-style question**
Which Pandas object is best for storing the full Student Results table?

**Answer:** DataFrame, because the data has several named columns and multiple rows.

> **Remember: a DataFrame is made of aligned Series.**

---

## 2. Series

A Series is a one-dimensional labelled array. Each value has an index label, which can be a number or a name.

### → Create a Series from a list

When a list is passed to `pd.Series()`, Pandas creates a default integer index starting at zero.

```python
scores = pd.Series([88, 72, 91], name="marks")
print(scores)
print("index:", scores.index.tolist())
print("values:", scores.values.tolist())
```

**OUTPUT :-**
```text
0    88
1    72
2    91
Name: marks, dtype: int64
index: [0, 1, 2]
values: [88, 72, 91]
```

### → Create a Series from a dictionary

Dictionary keys become index labels. This is useful when each value already has a meaningful name.

```python
levels = pd.Series({"Asha": 88, "Bilal": 72})
print(levels.to_dict())
```

**OUTPUT :-**
```text
{'Asha': 88, 'Bilal': 72}
```

### → Useful parts
* `index`: returns the labels.
* `values`: returns the underlying values.
* `name`: stores an optional label for the Series.

> **Use `pd.Series(values, index=labels)` when labels matter.**

*Use it when:* one field needs its own labels or calculations.

### Series: Access and Operations

#### → Label versus position

Use `.loc` to select by an index label. Use `.iloc` to select by integer position. A Series created from a dictionary uses its keys as labels.

```python
levels = pd.Series({"Asha": 88, "Bilal": 72})
print("Asha:", levels.loc["Asha"])
print("position 1:", levels.iloc[1])
print("plus 5:", (levels + 5).tolist())
```

**OUTPUT :-**
```text
Asha: 88
position 1: 72
plus 5: [93, 77]
```

#### → Vectorized calculations

A vectorized operation applies one expression to every value. It is shorter and clearer than manually looping through each element.

```python
scores = pd.Series([88, 72, 91])
print((scores + 5).tolist())
print((scores >= 80).tolist())
```

**OUTPUT :-**
```text
[93, 77, 96]
[True, False, True]
```

| Attribute | Meaning |
| :--- | :--- |
| `index` | Labels for values |
| `values` | Stored values |
| `dtype` | Value data type |
| `size` | Number of values |
| `shape` | Series dimensions |
| `isna()` | Missing-value mask |

**Exam-style question**
How do you read the second value in a Series?

**Answer:** Use `series.iloc[1]`. Position counting starts at zero.

*Use it when:* you need to inspect or calculate one labelled column.

---

## 3. DataFrame Basics

A DataFrame is a two-dimensional table with row labels and named columns. Columns may have different data types.

### → Create from a dictionary

Each dictionary key becomes a column name. Each list supplies that column's row values. All lists must have compatible lengths.

```python
small = pd.DataFrame({
    "name": ["Asha", "Bilal"],
    "marks": [88, 72]
})
print(small.to_string(index=False))
```

**OUTPUT :-**
```text
 name  marks
 Asha     88
Bilal     72
```

### → Create from a CSV string

A CSV string can be read without creating a file. `StringIO` makes the text behave like a file.

```python
from io import StringIO
students = pd.DataFrame(student_data)
csv_text = students.to_csv(index=False)
from_csv = pd.read_csv(StringIO(csv_text))
print("same shape:", students.shape == from_csv.shape)
print(from_csv.head(2).to_string(index=False))
```

**OUTPUT :-**
```text
same shape: True
 student_id  name department  semester  marks  attendance
        101  Asha         CS         1   88.0        95.0
        102 Bilal         CS         1   72.0        88.0
```

*Figure: The Student Results table has 10 rows and 6 named columns.*

> **DataFrame = rows + columns + labels.**

*Use it when:* your data naturally fits a table.

### Inspecting a DataFrame

#### → Fast inspection tools

| Method | What it shows |
| :--- | :--- |
| `head(n)` | First n rows |
| `tail(n)` | Last n rows |
| `shape` | (rows, columns) |
| `columns` | Column labels |
| `dtypes` | Data type per column |
| `info()` | Non-null counts and memory details |
| `describe()` | Numeric summary |

Use `head()` before editing data. Use `info()` to spot missing cells and unexpected types. `describe()` gives a quick numeric overview.

```python
print("shape:", students.shape)
print("columns:", students.columns.tolist())
print(students.dtypes.to_string())
print("marks mean:", round(students["marks"].mean(), 2))
```

**OUTPUT :-**
```text
shape: (10, 6)
columns: ['student_id', 'name', 'department', 'semester', 'marks',
  'attendance']
student_id      int64
name           object
department     object
semester        int64
marks         float64
attendance    float64
marks mean: 80.33
```

#### → A compact descriptive view

```python
print(students[["marks", "attendance"]].describe().round(1))
```

**OUTPUT :-**
```text
       marks  attendance
count    9.0         9.0
mean    80.3        90.0
std     12.6         8.5
min     59.0        76.0
25%     72.0        85.0
50%     84.0        90.0
75%     91.0        98.0
max     93.0        99.0
```

**Exam-style question**
Which property returns the number of rows and columns?

**Answer:** `students.shape`. It returns a tuple in the order `(rows, columns)`.

*Use it when:* checking a new dataset before analysis.

---

## 4. Reading and Writing Data

`read_csv()` loads comma-separated text into a DataFrame. `to_csv()` writes a DataFrame to a CSV file or text stream.

### → Useful `read_csv` options

| Option | Purpose |
| :--- | :--- |
| `sep` | Choose delimiter, such as `\|` or `;` |
| `header` | Choose the header row |
| `index_col` | Use a column as the row index |
| `usecols` | Read only selected columns |
| `nrows` | Read only the first n rows |

```python
from io import StringIO
mini = """student_id|name|marks
101|Asha|88
102|Bilal|72"""
pipe_df = pd.read_csv(StringIO(mini), sep="|")
print(pipe_df.to_string(index=False))
print("selected:", pd.read_csv(
    StringIO(csv_text), usecols=["name", "marks"], nrows=2
).to_dict("records"))
```

**OUTPUT :-**
```text
 student_id  name  marks
        101  Asha     88
        102 Bilal     72
selected: [{'name': 'Asha', 'marks': 88}, {'name': 'Bilal', 'marks':
  72}]
```

### → Index, selected columns and row limit

```python
import io
header_df = pd.read_csv(io.StringIO(csv_text), header=0)
indexed = pd.read_csv(io.StringIO(csv_text),
  index_col="student_id")
small = pd.read_csv(
    io.StringIO(csv_text), usecols=["name", "marks"],
      nrows=3
)
print("header:", header_df.columns[0])
print("index:", indexed.index.name)
print(small.to_string(index=False))
```

**OUTPUT :-**
```text
header: student_id
index: student_id
 name  marks
 Asha     88
Bilal     72
 Cara     91
```

### → Write CSV and JSON

Set `index=False` when you do not want the row index written as an extra CSV column. JSON can be created with `to_json()` and loaded with `read_json()`.

```python
csv_out = students.head(2).to_csv(index=False)
print(csv_out.strip())
json_out = students[["name", "marks"]].head(2).to_json(
    orient="records")
print(json_out)
```

**OUTPUT :-**
```text
student_id,name,department,semester,marks,attendance
101,Asha,CS,1,88.0,95.0
102,Bilal,CS,1,72.0,88.0
[{"name":"Asha","marks":88.0},{"name":"Bilal","marks":72.0}]
```

> **CSV export rule: use `to_csv(..., index=False)` for a clean table.**

**Exam-style question**
Which `read_csv` option reads only selected columns?

**Answer:** Use `usecols` with a list of chosen column names.

*Use it when:* moving tabular data between programs.

---

## 5. Selecting Data

### → Select one or several columns

One column selected with square brackets returns a Series. A list of column names returns a DataFrame.

```python
print(students["name"].head(3).tolist())
print(students[["name",
  "marks"]].head(2).to_string(index=False))
```

**OUTPUT :-**
```text
['Asha', 'Bilal', 'Cara']
 name  marks
 Asha   88.0
Bilal   72.0
```

### → `loc` and `iloc`

`loc` uses labels. `iloc` uses integer positions. This difference matters when an index is not the default 0, 1, 2 sequence.

| Selector | Example | Meaning |
| :--- | :--- | :--- |
| `loc` | `df.loc[0, 'name']` | Label 0, column name |
| `iloc` | `df.iloc[0, 1]` | First row, second column |
| `loc` | `df.loc[0:2]` | Label slice includes end label |
| `iloc` | `df.iloc[0:2]` | Position slice excludes end |

> **`loc`: labels (10, 20, 30)**
> **`iloc`: positions (0, 1, 2)**
> Choose labels with `loc`; choose integer positions with `iloc`.

```python
print(students[["name",
  "marks"]].head(3).to_string(index=False))
print("loc:", students.loc[0, "name"])
print("iloc:", students.iloc[1, 1])
```

**OUTPUT :-**
```text
 name  marks
 Asha   88.0
Bilal   72.0
 Cara   91.0
loc: Asha
iloc: Bilal
```

*Use it when:* choosing only the rows and columns needed for a task.

### Selecting Rows with Conditions

#### → Boolean filtering

A condition creates True or False values. Put the condition inside square brackets to keep only matching rows.

```python
passed = students[students["marks"] >= 70]
print(passed[["name",
  "marks"]].head(4).to_string(index=False))
chosen = students[(students["department"] == "CS") &
                  (students["semester"] == 1)]
print("CS semester 1:", chosen["name"].tolist())
```

**OUTPUT :-**
```text
 name  marks
 Asha   88.0
Bilal   72.0
 Cara   91.0
 Esha   78.0
CS semester 1: ['Asha', 'Bilal']
```

#### → Combine conditions

| Symbol | Meaning | Example |
| :--- | :--- | :--- |
| `&` | AND: both conditions | `(dept == 'CS') & (semester == 1)` |
| `\|` | OR: either condition | `(dept == 'CS') \| (dept == 'IT')` |
| `~` | NOT: reverse condition | `~(dept == 'DS')` |

Wrap each comparison in parentheses. Use `&` and `|` with Pandas Series. Python's `and` and `or` do not work for element-by-element Series comparisons.

```python
cs_or_it = (
  students[students["department"].isin(["CS","IT"])]
)
print(cs_or_it["department"].value_counts().to_dict())
```

**OUTPUT :-**
```text
{'CS': 3, 'IT': 3}
```

> **Use parentheses around each condition before combining it.**

**Exam-style question**
How do you select students with marks at least 80?

**Answer:** Use `students[students['marks'] >= 80]`.

### More Ways to Select Data

#### → `isin()` and `between()`

`isin()` checks whether each value belongs to a list. `between()` checks whether values fall inside a range; both return Boolean Series.

```python
selected = students.query("marks >= 80")
print(selected[["name",
  "marks"]].head(4).to_string(index=False))
print("between:", students["marks"].between(70, 90).sum())
print("in CS/IT:", students["department"].isin(["CS",
  "IT"]).sum())
```

**OUTPUT :-**
```text
name  marks
Asha   88.0
Cara   91.0
 Gia   84.0
Iman   93.0
between: 4
in CS/IT: 6
```

#### → `query()`

`query()` lets you write a row condition as a readable expression string. It is useful when a filter has several column comparisons.

```python
result = students.query("department == 'CS' and marks >= 80")
print(result["name"].tolist())
```

**OUTPUT :-**
```text
['Asha', 'Gia']
```

#### → Change a selected value with `loc`

Use `.loc[row_condition, column]` to update a value directly on the intended DataFrame.

```python
work = students.copy()
work.loc[work["name"] == "Bilal", "marks"] = 75
print(work.loc[1, ["name", "marks"]].to_dict())
```

**OUTPUT :-**
```text
{'name': 'Bilal', 'marks': 75.0}
```

**Exam-style question**
Which method checks membership in a list of departments?

**Answer:** `isin()`, for example `students['department'].isin(['CS','IT'])`.

---

## 6. Adding, Changing and Sorting

### → Add calculated columns

Assign a new column using a calculation. Pandas performs the calculation row by row and aligns the result with the DataFrame index.

```python
work = students.copy()
work["bonus_marks"] = work["marks"] + 5
work["result"] = np.where(work["marks"].isna(), "Not graded",
    np.where(work["marks"] >= 70, "Pass", "Fail"))
preview = work[["name", "bonus_marks", "result"]].head(4)
print(preview.to_string(index=False))
```

**OUTPUT :-**
```text
  name  bonus_marks result
  Asha         93.0   Pass
 Bilal         77.0   Pass
  Cara         96.0   Pass
Danish         70.0   Fail
```

### → Create a category with `np.where()`

```python
work = students.copy()
work["result"] = np.where(work["marks"].isna(), "Not graded",
    np.where(work["marks"] >= 70, "Pass", "Fail"))
print(work["result"].head(5).tolist())
```

**OUTPUT :-**
```text
['Pass', 'Pass', 'Pass', 'Fail', 'Pass']
```

### → Drop and rename

`drop()` removes selected rows or columns. `rename()` changes labels. Both return a new DataFrame unless you assign the result.

```python
work = students.rename(columns={"marks":"score"})
work = work.drop(columns=["attendance"])
print(work.columns.tolist())
```

**OUTPUT :-**
```text
['student_id', 'name', 'department', 'semester', 'score']
```

> **Keep the original table with `.copy()` before experimenting.**

*Use it when:* preparing columns for reports or analysis.

### Sorting and Simple Transformations

#### → Sort values and index

`sort_values()` orders rows using one or more columns. `sort_index()` orders rows by index labels. Use `ascending=False` for descending order.

```python
work = students.drop_duplicates().dropna(subset=["marks"]).copy()
work = work.sort_values("marks", ascending=False)
top3 = work[["name", "marks"]].head(3)
print(top3.to_string(index=False))
print("rounded:", students["marks"].apply(
    lambda value: round(value) if pd.notna(value) else value
).head(4).tolist())
```

**OUTPUT :-**
```text
name  marks
Iman   93.0
Cara   91.0
Asha   88.0
rounded: [88.0, 72.0, 91.0, 65.0]
```

```python
indexed = students.drop_duplicates().set_index("student_id")
print(indexed.sort_index(ascending=False).index[:3].tolist())
sorted_by_dept = students.drop_duplicates().sort_values(
    ["department", "marks"], ascending=[True, False]
)
preview = sorted_by_dept[["name", "department"]].head(4)
print(preview.to_string(index=False))
```

**OUTPUT :-**
```text
[109, 108, 107]
 name department
 Asha         CS
  Gia         CS
Bilal         CS
 Iman         DS
```

#### → `apply()` and `map()`

`map()` is useful for replacing Series values with a dictionary or function. `apply()` runs a function across values in a Series or along a DataFrame axis.

> **Use `drop_duplicates()` before ranking when repeated source rows are accidental.**

```python
print(students["name"].map(
    {"Asha":"A", "Bilal":"B"}
).head(3).tolist())
print(students["marks"].apply(
    lambda x: "NA" if pd.isna(x) else round(x)
).head(4).tolist())
print(students["semester"].astype("str").head(3).tolist())
```

**OUTPUT :-**
```text
['A', 'B', nan]
[88, 72, 91, 65]
['1', '1', '1']
```

#### → Change a data type

`astype()` converts a column to a chosen type. Check the values first; a value that cannot be converted may raise an error.

```python
sem_text = students["semester"].astype("str")
print(sem_text.dtype)
print(sem_text.head(3).tolist())
```

**OUTPUT :-**
```text
object
['1', '1', '1']
```

**Exam-style question**
Which method sorts rows by marks from highest to lowest?

**Answer:** Use `sort_values('marks', ascending=False)`.

---

## 7. Missing Values in Brief

A missing value means that a cell has no recorded value. Pandas commonly displays a missing numeric value as NaN.

### → Find missing values

`isna()` returns True for missing cells. Add `sum()` to count missing values in each column.

```python
print(students.isna().sum().to_dict())
filled = students.copy()
filled["marks"] = filled["marks"].fillna(filled["marks"].mean())
print("missing after fill:",
  int(filled["marks"].isna().sum()))
clean = students.dropna(subset=["marks"])
print("rows after dropna:", len(clean))
```

**OUTPUT :-**
```text
{'student_id': 0, 'name': 0, 'department': 0, 'semester': 0, 'marks':
  1, 'attendance': 1}
missing after fill: 0
rows after dropna: 9
```

### → Fill or remove
* `fillna(value)`: replace missing cells with a chosen value or calculated value.
* `dropna()`: remove rows or columns containing missing cells.

In this example, missing marks are filled with the column mean. That is a teaching choice, not a universal rule. Choose a method that makes sense for the real data.

```python
filled = students.copy()
filled["attendance"] = filled["attendance"].fillna(
    filled["attendance"].mean()
)
with_marks = students.dropna(subset=["marks"])
```

> **Check why a value is missing before filling or deleting it.**

### → Learn next

For a full workflow on detecting, investigating and treating missing data, continue with Data Cleaning & Handling Missing Values.

**Exam-style question**
Which method counts missing values by column?

**Answer:** Use `students.isna().sum()`.

*Use it when:* you need to see and handle blank cells before analysis.

---

## 8. GroupBy and Aggregation

`groupby()` splits rows into groups, applies a calculation to each group, and combines the results.

### → Split - apply - combine

`Split by department` → `Apply mean / sum` → `Combine summary`

*Figure: GroupBy turns detailed rows into grouped summaries.*

For Student Results, grouping by department compares CS, DS and IT. The raw table intentionally contains one duplicate Iman row, so these summaries count it twice. Deduplicate before reporting unique-student statistics.

### → Mean and sum

```python
by_dept = students.groupby("department")["marks"]
print(by_dept.mean().round(1).to_string())
print("counts:")
counts = students.groupby("department")["student_id"].count()
print(counts.to_string())
sizes = students.groupby("department").size()
print("sizes:", sizes.to_dict())
```

**OUTPUT :-**
```text
department
CS    81.3
DS    88.0
IT    71.7
counts:
department
CS    3
DS    4
IT    3
sizes: {'CS': 3, 'DS': 4, 'IT': 3}
```

### → `count()` versus `size()`

| Method | Counts |
| :--- | :--- |
| `count()` | Non-missing values in each selected column |
| `size()` | Rows in each group, including rows with missing cells |

Use `count()` when the number of recorded values matters. Use `size()` when every row should be counted.

> **`groupby()` is the split-apply-combine pattern.**

*Use it when:* comparing summaries across departments or semesters.

### Aggregation with One or More Keys

#### → `agg()` with several functions

`agg()` lets you calculate more than one summary in a single grouped operation. Named aggregation gives each result a clear output column.

```python
summary = students.groupby("department").agg(
    mean_marks=("marks", "mean"),
    total_marks=("marks", "sum"),
    student_rows=("student_id", "count")
).round(1)
print(summary.to_string())
print("two keys:")
print(students.groupby(["department",
  "semester"]).size().to_dict())
```

**OUTPUT :-**
```text
            mean_marks  total_marks  student_rows
department
CS                81.3        244.0             3
DS                88.0        264.0             4
IT                71.7        215.0             3
two keys:
{('CS', 1): 2, ('CS', 3): 1, ('DS', 2): 2, ('DS', 3): 2, ('IT', 1):
  1, ('IT', 2): 1, ('IT', 3): 1}
```

#### → Group by two columns

Pass a list of columns to `groupby()` when the summary needs more than one grouping level. The result uses a MultiIndex, which is a set of nested row labels.

```python
counts = students.groupby(["department", "semester"]).size()
print(counts.to_string())
```

**OUTPUT :-**
```text
department  semester
CS          1           2
            3           1
DS          2           2
            3           2
IT          1           1
            2           1
            3           1
```

#### → Common aggregations

| Function | Purpose |
| :--- | :--- |
| `mean()` | Average numeric value |
| `sum()` | Total |
| `min()` / `max()` | Smallest / largest |
| `count()` | Non-missing values |
| `size()` | Rows per group |
| `agg()` | Several summaries together |

**Exam-style question**
How do you calculate mean marks and total marks per department?

**Answer:** Group by department and use `agg()` with `mean` and `sum`.

*Use it when:* one report needs several measures for each group.

---

## 9. Combining Data

### → `concat()`: stack or place tables side by side

`pd.concat()` combines objects along an axis. Use `axis=0` to add rows and `axis=1` to add columns. The indexes are aligned.

```python
first = students.iloc[:3]
next_rows = students.iloc[3:5]
rows_joined = pd.concat([first, next_rows],
  ignore_index=True)
cols_joined = pd.concat(
    [students[["student_id", "name"]],
     students[["department", "marks"]]], axis=1
)
print("rows:", rows_joined.shape)
print("columns:", cols_joined.shape)
```

**OUTPUT :-**
```text
rows: (5, 6)
columns: (10, 4)
```

### → `merge()`: match rows using a key

`merge()` combines tables using matching key values. Here, Student Results is matched with the departments table using the shared department column.

```python
departments = pd.DataFrame({
    "department": ["CS", "IT", "DS"],
    "hod_name": ["Mira", "Omar", "Nina"]
})
merged = students.merge(departments, on="department", how="left")
preview = merged[["name", "department", "hod_name"]].head(4)
print(preview.to_string(index=False))
print("unmatched HOD:", int(merged["hod_name"].isna().sum()))
```

**OUTPUT :-**
```text
  name department hod_name
  Asha         CS     Mira
 Bilal         CS     Mira
  Cara         IT     Omar
Danish         IT     Omar
unmatched HOD: 0
```

### → Four common join types

* `inner` (A ∩ B)
* `left` (All A + matching B)
* `right` (All B + matching A)
* `outer` (All A ∪ B)

*Figure: Join diagrams: the shaded area shows which records are kept.*

| `how` | Rows kept |
| :--- | :--- |
| `inner` | Only matching keys |
| `left` | All left rows; matching right rows |
| `right` | All right rows; matching left rows |
| `outer` | All keys from both tables |

> **Use `on='department'` when both tables share that key.**

### Merge and Join in Practice

#### → Choose the correct key

The `on` argument names the matching column. The `how` argument selects the join type. Always check that the key represents the same meaning in both tables.

```python
for how in ["inner", "left", "right", "outer"]:
    result = students.merge(departments, on="department",
      how=how)
    print(how, "rows:", len(result))
```

**OUTPUT :-**
```text
inner rows: 10
left rows: 10
right rows: 10
outer rows: 10
```

#### → `join()`: align using an index

`DataFrame.join()` is convenient when the right table is indexed by the key. The left table can use `on=` to match one of its columns to that index.

```python
dept_index = departments.set_index("department")
sample = students[["student_id", "name",
  "department"]].head(3)
joined = sample.join(dept_index, on="department")
print(joined.to_string(index=False))
```

**OUTPUT :-**
```text
 student_id  name department hod_name
        101  Asha         CS     Mira
        102 Bilal         CS     Mira
        103  Cara         IT     Omar
```

#### → Quick comparison

| Method | Best starting point |
| :--- | :--- |
| `concat()` | Append rows or align columns |
| `merge()` | Match values in one or more columns |
| `join()` | Match using the index of another table |

**Exam-style question**
Which merge type keeps every row from the left table?

**Answer:** Use `how='left'`.

*Use it when:* combining student records with department information.

---

## 10. Useful Methods

### → Count and inspect categories

`value_counts()` counts each distinct value. `unique()` returns the distinct values. `nunique()` returns how many distinct values exist.

```python
print(students["department"].value_counts().to_dict())
print("unique:", students["department"].unique().tolist())
print("nunique:", students["department"].nunique())
print("duplicates:", int(students.duplicated().sum()))
print("after:", len(students.drop_duplicates()))
```

**OUTPUT :-**
```text
{'DS': 4, 'CS': 3, 'IT': 3}
unique: ['CS', 'IT', 'DS']
nunique: 3
duplicates: 1
after: 9
```

### → Find duplicate rows

### Text and Date Methods

#### → Simple string methods

The `.str` accessor applies text operations to every value in a Series. It helps standardize text, search for patterns and replace characters.

```python
names = students["name"]
print(names.str.lower().head(3).tolist())
print(names.str.upper().head(3).tolist())
print(names.str.contains("a", case=False).sum())
print(names.str.replace("a", "@", case=False)
      .head(3).tolist())
print(names.str.split("a").head(2).tolist())
```

**OUTPUT :-**
```text
['asha', 'bilal', 'cara']
['ASHA', 'BILAL', 'CARA']
10
['@sh@', 'Bil@l', 'C@r@']
[['Ash', ''], ['Bil', 'l']]
```

| Method | Use |
| :--- | :--- |
| `str.lower()` / `str.upper()` | Change letter case |
| `str.contains(text)` | Find matching text |
| `str.replace(old, new)` | Replace part of text |
| `str.split(separator)` | Split text into parts |

#### → Clean inconsistent spacing and case

Use `str.strip()` to remove leading or trailing spaces and `str.title()` to standardize capitalization when title case is appropriate.

```python
clean_names = students["name"].str.strip().str.title()
print(clean_names.head(3).tolist())
```

**OUTPUT :-**
```text
['Asha', 'Bilal', 'Cara']
```

### Dates and the `dt` Accessor

#### → Convert text to datetime

Use `pd.to_datetime()` to convert date-like text into datetime values. The `.dt` accessor then reads parts such as year, month, day and day name.

```python
exam_days = pd.to_datetime(pd.Series(["2024-01-10",
    "2024-02-12"]))
print("months:", exam_days.dt.month.tolist())
print("years:", exam_days.dt.year.tolist())
mixed = pd.to_datetime(pd.Series(["2024-01-10",
    "not-a-date"]), errors="coerce")
print("invalid dates:", int(mixed.isna().sum()))
```

**OUTPUT :-**
```text
months: [1, 2]
years: [2024, 2024]
invalid dates: 1
```

| Accessor | Returns |
| :--- | :--- |
| `.dt.year` | Year number |
| `.dt.month` | Month number (1–12) |
| `.dt.day` | Day of month |
| `.dt.day_name()` | Weekday name |

Invalid dates: `errors='coerce'` converts unparseable values to NaT, which can then be found with `isna()`. When a source uses a consistent date format, specify `format=` to make parsing clearer.

> **Always inspect invalid dates before using date-based summaries.**

**Exam-style question**
How do you get the month number from a datetime Series?

**Answer:** Use `date_series.dt.month` after converting the values with `pd.to_datetime()`.

---

## 11. Pivot Tables and Crosstab

### → `pivot_table()`

`pivot_table()` reshapes data into a summary table. Choose a value column, a row index, an optional column grouping and an aggregation function.

```python
pivot = students.pivot_table(
    values="marks", index="department", columns="semester",
    aggfunc="mean"
).round(1)
print(pivot.fillna("-").to_string())
print("crosstab:")
print(pd.crosstab(students["department"],
  students["semester"]).to_string())
```

**OUTPUT :-**
```text
semester       1     2     3
department
CS          80.0     -  84.0
DS             -  78.0  93.0
IT          91.0  65.0  59.0
crosstab:
semester    1  2  3
department
CS          2  0  1
DS          0  2  2
IT          1  1  1
```

### → `crosstab()`

`pd.crosstab()` counts combinations of category values. It is useful when you want a frequency table rather than a numeric summary.

```python
table = pd.crosstab(students["department"],
  students["semester"])
print(table.to_string())
```

**OUTPUT :-**
```text
semester    1  2  3
department
CS          2  0  1
DS          0  2  2
IT          1  1  1
```

> **This crosstab counts source rows, including the duplicate. Use `drop_duplicates()` for unique-student counts.**

| Tool | Typical question |
| :--- | :--- |
| `pivot_table()` | What is the mean mark by department and semester? |
| `crosstab()` | How many student rows are in each department and semester? |

> **Use `pivot_table` for summarized values; use `crosstab` for counts.**

**Exam-style question**
Which function creates a frequency table for department and semester?

**Answer:** Use `pd.crosstab()` with the two category columns.

*Use it when:* turning long records into a compact report.

---

## 12. Quick Plotting with Pandas

Pandas plotting is a quick way to explore a DataFrame. It uses Matplotlib behind the scenes. Use `df.plot()` for a chart and `Series.plot(kind='hist')` for a histogram.

### → Bar chart and line chart
* **Bar chart:** Mean marks by department — Y-axis: Mean marks (0 to 80); X-axis: Department (CS, DS, IT)
* **Line chart:** Mean marks by semester — Y-axis: Mean marks (72 to 84); X-axis: Semester (1.00 to 3.00)

### → Histogram
* **Histogram:** Distribution of marks — Y-axis: Frequency (0.0 to 3.0); X-axis: Marks (60 to 90)

### → How to read each chart

**Bar chart:** compare a value across separate groups, such as department averages.

**Line chart:** follow a value across an ordered sequence, such as semester averages.

**Histogram:** see how numeric values are spread across value ranges.

| Chart | Useful question |
| :--- | :--- |
| Bar | Which department has a higher mean? |
| Line | How does the mean change by semester? |
| Histogram | Where do most marks fall? |

> **Give every chart a clear title and labelled axes.**

```python
import matplotlib.pyplot as plt
df = students.drop_duplicates()
dept_mean = df.groupby("department")["marks"].mean()
dept_mean.plot(kind="bar", color="#4474C5")
plt.title("Mean marks by department", fontsize=9)
plt.xlabel("Department", fontsize=9)
plt.ylabel("Mean marks", fontsize=9)
plt.tick_params(axis="both", labelsize=9)
plt.tight_layout()
plt.savefig("pandas_department_bar.png", dpi=200)
plt.close()

term_mean = df.groupby("semester")["marks"].mean()
term_mean.plot(kind="line", marker="o", color="#4474C5")
plt.title("Mean marks by semester", fontsize=9)
plt.xlabel("Semester", fontsize=9)
plt.ylabel("Mean marks", fontsize=9)
plt.tick_params(axis="both", labelsize=9)
plt.tight_layout()
plt.savefig("pandas_semester_line.png", dpi=200)
plt.close()

df["marks"].dropna().plot(kind="hist", bins=5,
  color="#4474C5")
plt.title("Distribution of marks", fontsize=9)
plt.xlabel("Marks", fontsize=9)
plt.ylabel("Frequency", fontsize=9)
plt.tick_params(axis="both", labelsize=9)
plt.tight_layout()
plt.savefig("pandas_marks_hist.png", dpi=200)
plt.close()
print("Saved three plots at 200 dpi.")
```

**OUTPUT :-**
```text
Saved three plots at 200 dpi.
```

Set titles and axis labels before saving. Use `dpi=200` for a clear image. These charts are quick checks, not a replacement for a complete visualization design.

*Use it when:* you want a fast first look at values and patterns.

*Learn next:* Data Visualization with Matplotlib & Seaborn.

**Exam-style question**
Which Pandas plot kind is suitable for a frequency distribution?

**Answer:** Use the `hist` plot kind on a numeric Series.

---

## 13. Case Study: Analysing Student Results

### → Questions to answer
* Which departments have the strongest average marks?
* How many rows are Pass, Fail, or Not graded?
* Which students have the highest marks?
* Can every student row be matched to a department HOD?

### → Load, inspect and clean

Remove the duplicate row. For this demonstration, fill missing numeric values for summary calculations, but retain a flag so a student with missing marks remains Not graded until verified.

```python
import io
case = pd.read_csv(io.StringIO(csv_text))
case = case.drop_duplicates().copy()
missing_marks = case["marks"].isna()
case["marks"] = case["marks"].fillna(case["marks"].mean())
case["attendance"] = case["attendance"].fillna(
    case["attendance"].mean()
)
case["result"] = np.where(missing_marks, "Not graded",
    np.where(case["marks"] >= 70, "Pass", "Fail"))
print("rows after cleaning:", len(case))
mean_by_dept = case.groupby("department")["marks"].mean().round(1)
print("mean marks by department:")
print(mean_by_dept.to_string())
print("result counts:", case["result"].value_counts().to_dict())
```

**OUTPUT :-**
```text
rows after cleaning: 9
mean marks by department:
department
CS    81.3
DS    83.2
IT    71.7
result counts: {'Not graded': 1, 'Pass': 6, 'Fail': 2}
```

### → Merge and find top students

Create the department lookup table once, then merge it with the cleaned results using the shared department key.

```python
departments = pd.DataFrame({
    "department": ["CS", "IT", "DS"],
    "hod_name": ["Mira", "Omar", "Nina"]
})
top = case.sort_values("marks", ascending=False)
print(top[["name", "department",
  "marks"]].head(3).to_string(index=False))
with_hod = case.merge(departments, on="department",
  how="left")
print("HOD matched:", with_hod["hod_name"].notna().all())
```

**OUTPUT :-**
```text
name department  marks
Iman         DS   93.0
Cara         IT   91.0
Asha         CS   88.0
HOD matched: True
```

**Interpretation:** the cleaning step leaves nine unique student records. The group summary and result counts are now based on the cleaned table.

### Case Study: Review and Findings

#### → Pivot summary

```python
case_pivot = case.pivot_table(
    values="marks", index="department", columns="semester",
    aggfunc="mean"
).round(1)
print(case_pivot.fillna("-").to_string())
```

**OUTPUT :-**
```text
semester       1     2     3
department
CS          80.0     -  84.0
DS             -  78.4  93.0
IT          91.0  65.0  59.0
```

#### → One chart
* **Bar chart:** Cleaned mean marks by department — Y-axis: Mean marks (0, 50); X-axis: Department (CS, DS, IT)

The bar chart compares mean marks by department after the duplicate row is removed and the missing marks are filled. The DS mean changes because the missing mark is filled before grouping.

#### → Findings in simple words
* The cleaned table contains one row for each unique student record.
* Result labels are Pass, Fail, or Not graded.
* The department lookup adds an HOD name to each matching student row.

#### → Review checklist
* Inspect shape, columns and dtypes.
* Check missing values and duplicate rows.
* Choose a documented cleaning rule.
* Create derived columns only when needed.
* Group, merge and verify the output.
* Label charts and explain what they show.

**Exam-style question**
Why should the merge key be checked before combining tables?

**Answer:** A wrong key can attach unrelated HOD details or create incorrect row matches.

---

## 14. Common Beginner Mistakes

1. **Chained indexing**
   * **Wrong:** `df[df.marks > 70]['result'] = 'Pass'`
   * **Why:** this can trigger `SettingWithCopyWarning`; the assignment may not update the original.
   * **Correct:** `df.loc[df.marks > 70, 'result'] = 'Pass'`

2. **`and` / `or` for Series**
   * **Wrong:** `(df.marks > 70) and (df.attendance > 80)`
   * **Why:** `and`/`or` expect one truth value, not a Series of values.
   * **Correct:** `(df.marks > 70) & (df.attendance > 80)`

3. **Forgetting returned copies**
   * **Wrong:** `df.drop(columns=['attendance'])`
   * **Why:** many methods return a new DataFrame.
   * **Correct:** `df = df.drop(columns=['attendance'])`

4. **Mixing `loc` and `iloc`**
   * **Wrong:** `df.iloc['Asha']`
   * **Why:** `iloc` expects integer positions.
   * **Correct:** `df.loc[df.name == 'Asha']`

5. **Merging on the wrong key**
   * **Wrong:** `students.merge(departments, on='name')`
   * **Why:** `name` is not the shared department key.
   * **Correct:** `students.merge(departments, on='department')`

6. **Exporting the index**
   * **Wrong:** `df.to_csv('results.csv')`
   * **Why:** the row index is written as an extra column.
   * **Correct:** `df.to_csv('results.csv', index=False)`

> **Use `.loc` for safe assignment, `&` / `|` for Series filters, and `index=False` for CSV export.**

*Use it when:* reviewing code before trusting or submitting an analysis.

---

## 15. Ten Practice Questions with Answers

### → Questions 1–5
* **Q1.** Create a DataFrame from a dictionary with name and marks.
* **Q2.** Filter Student Results to keep marks of 80 or more.
* **Q3.** Select only name and marks for the first two rows.
* **Q4.** Add a result column using 70 as the Pass threshold.
* **Q5.** Sort students by marks from highest to lowest.

### → Worked answers

The code below answers each question in order. Read the comments, run the code, and compare your output with the console.

```python
# Q1: Create a small DataFrame
q1 = pd.DataFrame({"name": ["Asha", "Bilal"], "marks": [88, 72]})
print("Q1:", q1.to_dict("records"))

# Q2: Filter marks >= 80
q2 = students.drop_duplicates()
q2 = q2[q2["marks"] >= 80]
print("Q2:", q2["name"].tolist())

# Q3: Select two columns
q3 = students[["name", "marks"]].head(2)
print("Q3:")
print(q3.to_string(index=False))

# Q4: Add result column
q4 = students.copy()
q4["result"] = np.where(q4["marks"].isna(), "Not graded",
    np.where(q4["marks"] >= 70, "Pass", "Fail"))
print("Q4:", q4["result"].head(4).tolist())

# Q5: Sort by marks descending
q5 = students.drop_duplicates()
q5 = q5.sort_values("marks", ascending=False)
print("Q5:", q5["name"].head(3).tolist())
```

**OUTPUT :-**
```text
Q1: [{'name': 'Asha', 'marks': 88}, {'name': 'Bilal', 'marks': 72}]
Q2: ['Asha', 'Cara', 'Gia', 'Iman']
Q3:
 name  marks
 Asha   88.0
Bilal   72.0
Q4: ['Pass', 'Pass', 'Pass', 'Fail']
Q5: ['Iman', 'Cara', 'Asha']
```

> **Try each question without looking at the answer, then check the output.**

*Revision tip:* practise selecting, filtering and sorting before moving to grouped summaries.

### Practice Questions with Answers

#### → Questions 6–10
* **Q6.** Group by department and calculate mean marks and row count.
* **Q7.** Fill missing marks with the mean and check the missing count.
* **Q8.** Merge students with the departments table using department.
* **Q9.** Count department values.
* **Q10.** Create a pivot table of mean marks.

The source table contains one duplicate row. Q6 counts source rows; use `drop_duplicates()` first when you need unique-student counts.

#### → Worked answers and real output

This complete run uses the same Student Results table and departments lookup used throughout the guide.

```python
# Q6: Group by department with two summaries
q6 = students.groupby("department").agg(
    mean_marks=("marks", "mean"),
    rows=("student_id", "size")
).round(1)
print("Q6:")
print(q6.to_string())

# Q7: Fill missing marks with the column mean
q7 = students.copy()
q7["marks"] = q7["marks"].fillna(q7["marks"].mean())
print("Q7 missing:", int(q7["marks"].isna().sum()))

# Q8: Build and merge the HOD lookup
departments = pd.DataFrame({
    "department": ["CS", "IT", "DS"],
    "hod_name": ["Mira", "Omar", "Nina"]
})
q8 = students.merge(departments, on="department", how="left")
preview = q8[["name", "hod_name"]].head(3)
print("Q8:")
print(preview.to_string(index=False))

# Q9: Count department values
print("Q9:",
  students["department"].value_counts().to_dict())

# Q10: Create a pivot table of mean marks
q10 = students.pivot_table(
    values="marks", index="department", columns="semester",
    aggfunc="mean"
).round(1)
print("Q10:")
print(q10.fillna("-").to_string())
```

**OUTPUT :-**
```text
Q6:
            mean_marks  rows
department
CS                81.3     3
DS                88.0     4
IT                71.7     3
Q7 missing: 0
Q8:
 name hod_name
 Asha     Mira
Bilal     Mira
 Cara     Omar
Q9: {'DS': 4, 'CS': 3, 'IT': 3}
Q10:
semester       1     2     3
department
CS          80.0     -  84.0
DS             -  78.0  93.0
IT          91.0  65.0  59.0
```

**Exam-style question**
Why is the row count in Q6 different from count of marks?

**Answer:** The row count uses `size()`, so it includes rows where marks is missing. A column `count()` skips missing marks.

*Revision tip:* check group sizes, missing values and join keys before trusting a summary.

---

## 16. Quick Revision Cheat Sheet

| Task | Pandas pattern |
| :--- | :--- |
| Create Series | `pd.Series([10, 20, 30])` |
| Create DataFrame | `pd.DataFrame(data)` |
| Read CSV | `pd.read_csv('file.csv')` |
| Inspect | `df.head(); df.shape; df.info()` |
| Select column | `df['marks']` |
| Select rows | `df.loc[0:2]` (labels) / `df.iloc[0:2]` (positions) |
| Filter | `df[df['marks'] >= 70]` |
| Add column | `df['bonus'] = df['marks'] + 5` |
| Rename | `df = df.rename(columns={'old':'new'})` |
| Drop | `df = df.drop(columns=['attendance'])` |
| Sort | `df.sort_values('marks', ascending=False)` |
| Missing | `df.isna(); df = df.fillna(value); df = df.dropna()` |
| Group | `df.groupby('department')['marks'].mean()` |
| Merge | `left.merge(right, on='key', how='left')` |
| Pivot | `df.pivot_table(values='marks', index='department')` |
| Plot | `df.plot(kind='bar'); df['marks'].plot(kind='hist')` |
| Write CSV | `df.to_csv('out.csv', index=False)` |

> **`loc` selects labels • `iloc` selects positions • `&` means AND • `|` means OR**

### → What to learn next
* **NumPy Basics Cheat Sheet** — arrays and vectorized numerical operations.
* **Data Cleaning & Handling Missing Values** — a complete cleaning workflow.
* **Exploratory Data Analysis (EDA) Checklist** — structured dataset exploration.
* **Data Visualization with Matplotlib & Seaborn** — chart design and customization.
* **Statistics for Data Science** — core statistical ideas.
* **Machine Learning topics** — model training and evaluation.
* **Further Pandas topics:** MultiIndex, time-series resampling, categorical data, performance tuning, SQL databases and Excel files.

---

## 17. Interview-Style Quick Questions

1. **Series vs DataFrame?**
   A Series is one-dimensional and labelled. A DataFrame is two-dimensional and contains one or more aligned columns.

2. **`loc` vs `iloc`?**
   `loc` selects by labels; `iloc` selects by integer positions.

3. **`merge` vs `join` vs `concat`?**
   `merge` matches key values, `join` commonly aligns on an index, and `concat` stacks or aligns objects along an axis.

4. **What does `groupby` do?**
   It splits rows into groups, applies calculations and combines the results.

5. **How do you handle missing data?**
   Inspect with `isna()`, then choose a reasoned `fillna()` or `dropna()` strategy.

6. **`apply` vs `map`?**
   `map` is a Series method for mapping values; `apply` applies a function across a Series or DataFrame axis.

7. **Copy vs view?**
   A deep copy is independent of the original data. A view may share underlying data; use `.copy()` when you need a separate object to edit.

> **In an interview, explain what a method returns and whether it changes the original object.**

### → Final self-check
* Can you create a Series and a DataFrame?
* Can you select, filter and update rows safely?
* Can you inspect missing values and duplicates?
* Can you group and combine two tables?
* Can you explain a chart in plain English?

Keep practising with the same small dataset until each operation feels natural. Then repeat the tasks with a dataset of your own.