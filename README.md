# Insurance Claims Dataset Assessment

## Overview

This repository contains a comprehensive analysis of insurance transaction data for healthcare providers. The dataset tracks insurance claims, payments, and patient demographics to understand financial performance, payer behavior patterns, and client preferences in the healthcare insurance ecosystem.

## Dataset Description

### Problem Statement
The dataset aims to track insurance transactions for healthcare clients, including records of insurance providers, claims, payment status, and patient details. This data is crucial for understanding:
- Financial performance of insurance providers
- Trends in payer behavior
- Client preferences and payment patterns
- Healthcare transaction efficiency

### Data Dictionary

| Column | Description | Data Type |
|--------|-------------|-----------|
| `InvNumber` | Unique identifier for each claim and payment tracking | Integer |
| `InvDate` | Date when payer received the invoice | DateTime |
| `age` | Age of the patient | DateTime (converted to age in years) |
| `Statecode` | Abbreviated state names | String |
| `type` | Payer type (Inactive, Primary Third Party, Third Party Reimbursement, Self, Combination of benefits) | String |
| `InvAmount` | Total amount to be paid by the payer | Float (binned) |
| `AmountPaid` | Amount actually paid by the payer | Float (binned) |
| `status` | Transaction status (Paid, PartiallyPaid, NotPaid) | String |
| `callcount` | Number of calls made to the payer | Integer |
| `payer` | Insurance provider/payer name | String |

### Dataset Statistics
- **Total Records**: 132,064 (original) → 114,247 (after cleaning)
- **Features**: 12 original columns → 9 final columns
- **Time Period**: 2018-2020
- **Memory Usage**: ~8.7 MB (cleaned dataset)

## Data Quality & Cleaning

### Issues Identified
1. **Missing Values**:
   - `AmountPaid`: 40.9% missing (treated as 0 for unpaid claims)
   - `remindercount`: 40.8% missing (column removed)
   - `payer`: 12.3% missing (rows removed)

2. **Data Inconsistencies**:
   - Duplicate payer names (Medicare/MEDICARE, etc.)
   - Invalid state codes and abbreviations
   - Age column with string values and date errors
   - Negative payment amounts

3. **Outliers**:
   - Extreme values in `InvAmount` and `AmountPaid`
   - Outliers removed using 99.9th percentile threshold

### Cleaning Process
1. **Data Type Corrections**: Converted age to proper datetime format
2. **Missing Value Treatment**: 
   - Filled `AmountPaid` nulls with 0 for unpaid claims
   - Removed rows with missing critical information
3. **Standardization**: 
   - Unified payer name variations
   - Corrected state code abbreviations
   - Grouped rare categories as "others"
4. **Feature Engineering**:
   - Extracted year, month, day, and season from dates
   - Calculated patient age from birth date
   - Binned continuous variables for analysis

## Key Insights

### Payment Patterns
- **BCBS, AETNA, MEDICARE, and UHC** are the most reliable payers with higher paid claims
- **Self-Pay** patients show higher incidence of unpaid claims, especially for patients under 60
- Most payers settle less than 10% of total invoice amounts, indicating prevalent partial payments

### Geographic Distribution
- **New York** has the highest number of patients claiming insurance
- **California** shows more self-pay issues compared to other states
- **New York and New Jersey** demonstrate robust payment systems across various payer types

### Temporal Trends
- Majority of claims were filed during **winter season**
- Peak activity observed in **2019**
- Claims concentrated in **2018-2020** period

### Patient Demographics
- Patients with 'NotPaid' and 'PartiallyPaid' claims typically fall within **40-60 age range**
- Patients with 'Paid' claims are clustered between **45-65 years**
- Medicare patients under 65 were filtered out (data quality improvement)

### Payer Performance
- **TPR (Third Party Reimbursement)** is the most commonly used insurance type
- **COB (Combination of Benefits)** shows concerning trends with more unpaid claims
- **Commercial Insurance** patients under 40 have elevated unpaid claims

## Files Structure

```
├── README.md                           # This file
├── Starmark_Dataset-Assessment.ipynb   # Main analysis notebook
└── Invoicedata11.xlsx                  # Original dataset (not included)
```

## Usage

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

### Running the Analysis
1. Ensure the original Excel file `Invoicedata11.xlsx` is in the same directory
2. Open `Starmark_Dataset-Assessment.ipynb` in Jupyter Notebook
3. Run all cells to reproduce the analysis

### Key Analysis Sections
1. **Data Understanding**: Initial exploration and data quality assessment
2. **Data Cleaning**: Comprehensive preprocessing and feature engineering
3. **Statistical Analysis**: Descriptive statistics and visualizations
4. **Insights Generation**: Business intelligence and recommendations

## Recommendations

### For Healthcare Providers
1. **Focus on Self-Pay Optimization**: Implement better payment processes and patient education
2. **Monitor High-Value Claims**: Develop strategies for complex, high-amount transactions
3. **Geographic Strategy**: Leverage successful payment patterns from New York/New Jersey
4. **Age-Specific Approaches**: Target 40-60 age group with tailored payment solutions

### For Insurance Companies
1. **Improve COB Processes**: Address combination of benefits claim handling
2. **Commercial Insurance Review**: Investigate payment processes for under-40 patients
3. **Call Center Optimization**: Focus on single-call resolution strategies

## Technical Notes

- **Data Source**: Healthcare insurance transaction records
- **Analysis Period**: 2018-2020
- **Processing**: Python with pandas, numpy, matplotlib, seaborn
- **Data Quality**: Comprehensive cleaning with outlier removal and standardization
- **Feature Engineering**: Time-based features, age calculation, and categorical binning

## Contributing

This analysis serves as a foundation for healthcare insurance data analysis. Contributions for:
- Additional statistical tests
- Machine learning models for payment prediction
- Extended temporal analysis
- Geographic mapping visualizations

are welcome.

## License

This project is for educational and research purposes. Please ensure compliance with healthcare data privacy regulations (HIPAA, etc.) when working with similar datasets.

---

**Note**: This dataset analysis provides insights into healthcare insurance transaction patterns and can be used for business intelligence, process optimization, and strategic decision-making in healthcare finance.
