# Hotel Booking Demand – Exploratory Data Analysis (EDA)

## Project Overview

The **Hotel Booking Demand EDA Project** focuses on analyzing hotel booking data to understand customer booking patterns, cancellation behavior, guest preferences, and important factors affecting hotel reservations.

The project uses Python and data analysis libraries to perform data cleaning, exploratory data analysis, data visualization, and automated report generation.

## Objectives

- Understand hotel booking trends and customer behavior.
- Analyze booking cancellations and identify possible patterns.
- Explore customer demographics and country-wise bookings.
- Examine lead time, length of stay, and booking channels.
- Identify important factors related to hotel cancellations.
- Generate meaningful insights to support better business decisions.

## Tools and Technologies

- **Python** – Data analysis and programming
- **Pandas** – Data cleaning and manipulation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Sweetviz** – Automated Exploratory Data Analysis
- **Jupyter Notebook / Google Colab** – Development environment

## Project Structure

```text
Hotel-Booking-Demand-EDA-Project/
│
└── Hotel Demand Project/
    │
    ├── 01_Hotel_Booking_Demand_EDA_Project_Assignment.pdf
    ├── Hotel_Booking_Demand_EDA_Project.ipynb
    ├── hotel_bookings.csv
    ├── hotel_bookings_original.csv
    ├── hotel_bookings_cleaned.csv
    ├── hotel_booking_eda_report.html
    └── hotel_booking_cancellation_report.html
```

## Dataset Description

The project uses hotel booking demand data containing information about hotel reservations.

Some of the important variables explored include:

- Hotel type
- Lead time
- Arrival date
- Number of guests
- Length of stay
- Meal preferences
- Country
- Market segment
- Distribution channel
- Deposit type
- Customer type
- Booking changes
- Previous cancellations
- Reservation status
- Cancellation status

## Project Workflow

### 1. Data Loading
- Import the dataset using Pandas.
- Understand the dataset structure.
- Examine rows, columns, and data types.

### 2. Data Cleaning
- Identify and handle missing values.
- Detect and remove duplicate records.
- Prepare the dataset for analysis.
- Save the original and cleaned datasets separately.

### 3. Exploratory Data Analysis
- Perform univariate and multivariate analysis.
- Analyze booking and cancellation patterns.
- Explore customer preferences.
- Examine country-wise booking distribution.
- Study lead time and length of stay.

### 4. Data Visualization
Use Matplotlib and Seaborn to create charts and understand patterns in the dataset.

### 5. Sweetviz Analysis
Generate automated EDA reports to understand the dataset and examine cancellation-related patterns.

## Reports

Two HTML reports are included in the project:

1. **Hotel Booking EDA Report:** Provides an overall statistical overview of the dataset.
2. **Hotel Booking Cancellation Report:** Focuses on patterns associated with booking cancellations.

Open the HTML files in a web browser to explore the reports.

## Key Areas of Analysis

- Hotel booking distribution
- Booking cancellation patterns
- Country-wise customer distribution
- Lead time analysis
- Length of stay analysis
- Customer and market segment analysis
- Deposit type and reservation status analysis

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/Premchandu-chukka/Hotel-Booking-Demand-EDA-Project.git
```

2. Open the project folder:

```bash
cd Hotel-Booking-Demand-EDA-Project
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn sweetviz jupyter
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Hotel_Booking_Demand_EDA_Project.ipynb` and run the cells.

**Note:** Update dataset file paths if necessary before running the notebook.

## Conclusion

This project demonstrates the practical application of Python-based data analytics techniques to hotel booking data. Through data cleaning, exploratory analysis, visualization, and automated reporting, the project helps explore booking trends and cancellation patterns.

It also demonstrates the ability to transform raw data into meaningful insights using Python data analysis tools.

## Author

**Premchandu Chukka**

GitHub: [Premchandu-chukka](https://github.com/Premchandu-chukka)

Project Repository: [Hotel Booking Demand EDA Project](https://github.com/Premchandu-chukka/Hotel-Booking-Demand-EDA-Project)

---

*This project was developed as part of my Data Analytics learning journey.*
