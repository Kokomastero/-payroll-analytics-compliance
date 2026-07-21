# 💸 Payroll Analytics & Compliance Dashboard
### *"Is Our Payroll Accurate, Compliant and Cost-Efficient — Or Are We Flying Blind?"*

> **Power BI | DAX | Power Query | Excel | Payroll Analytics | PAYE Compliance | Pension Reform Act | HR Analytics**

<img width="1693" height="787" alt="Payroll Budget Overview" src="https://github.com/user-attachments/assets/b1ca4652-0a83-4359-b60d-74b50dd4106c" />


---

## 📌 The Business Problem

Payroll is the single most sensitive HR process in any organisation. Get it wrong and you don't just lose money — you lose employee trust, expose the company to regulatory penalties and create legal liabilities that can take months to resolve.

Yet most organisations run payroll month after month without ever auditing whether the numbers are actually correct. Errors accumulate quietly. PAYE deductions drift. Pension contributions get missed. And nobody connects the dots until an employee complains — or worse, until a FIRS audit arrives.

This project was built to answer one master question across three specific decisions:

> *"Is our payroll accurate, compliant and cost-efficient — or are we flying blind?"*

**Decision 1 — CFO / Finance Director:**
*"Where is our payroll budget going — and is it under control?"*

**Decision 2 — HR Manager:**
*"Are employees being paid the correct amount every month?"*

**Decision 3 — Compliance Officer:**
*"Are we fully compliant with PAYE, pension and statutory obligations?"*

---

## 📁 Repository Structure

```
payroll-analytics-compliance/
│
├── 📁 dataset/
│   └── Payroll_Analytics_Dataset_MESSY.xlsx    # Raw messy dataset (630 records, 25 columns)
│
├── 📁 screenshots/
│   ├── Payroll_Budget_Overview.png             # Page 1 — Payroll Budget Overview
│   ├── Payroll_Accuracy_Analysis.png           # Page 2 — Payroll Accuracy Analysis
│   └── Compliance_Analysis.png                 # Page 3 — Compliance & Statutory Obligations
│
├── 📁 pbix/
│   └── Payroll_Analytics_Compliance.pbix       # Power BI project file
│
└── README.md
```

---

## 📂 About the Dataset

### Why a Messy Dataset?

Unlike my previous three projects which used cleanly generated synthetic datasets, Project 4 was built on a deliberately messy dataset to simulate what real-world payroll data actually looks like before anyone cleans it. Real payroll data is never clean — it contains duplicate records, inconsistent formatting, missing values, calculation errors and compliance violations that accumulate over months of manual processing.

The dataset was generated using **Python (pandas, numpy)** with **10 intentional data quality issues** built in — because demonstrating that you can identify and resolve data problems before building visuals is as important as the dashboard itself.

### Dataset Overview

- **630 rows** (including duplicates) across **150 unique employees**
- **25 columns** covering employee details, payroll components, statutory deductions and payment status
- **12 months** of payroll data — January to December 2024
- **9 departments** across **6 Nigerian cities**

### How Payroll Was Calculated

All payroll figures were calculated using real Nigerian statutory formulas:

**Gross Pay Structure:**
```
Basic Salary
+ Housing Allowance (20% of Basic)
+ Transport Allowance (10% of Basic)
= Gross Salary
+ Overtime Pay (0–15% of Basic)
= Total Gross Pay
```

**Nigerian PAYE Calculation (2024 Tax Bands):**
```python
# Consolidated Relief Allowance (CRA)
CRA = max(₦200,000, gross_annual * 0.01) + gross_annual * 0.20

# Taxable Income = Annual Gross - CRA
# Tax Bands:
# First ₦300,000      → 7%
# Next  ₦300,000      → 11%
# Next  ₦500,000      → 15%
# Next  ₦500,000      → 19%
# Next  ₦1,600,000    → 21%
# Above ₦3,200,000    → 24%

Monthly PAYE = Annual Tax / 12
```

**Statutory Deductions:**
```
PAYE Tax (monthly)           = Annual tax ÷ 12
Employee Pension              = Total Gross × 8%   (Pension Reform Act 2014)
Employer Pension              = Total Gross × 10%  (Pension Reform Act 2014)
NHF Deduction                 = Basic Salary × 2.5% (National Housing Fund)
NHIS Deduction                = Total Gross × 1.5%  (National Health Insurance)

Net Pay = Total Gross - PAYE - Employee Pension - NHF - NHIS
```

---

## 🧹 Data Cleaning Process

Before building a single visual, the dataset was audited and cleaned in **Power Query**. Here are the 10 data quality issues that were identified and resolved:

| # | Issue Found | How It Was Fixed |
|---|-------------|-----------------|
| 1 | **Duplicate rows** — 30 duplicate payroll records | Removed using Power Query Remove Duplicates |
| 2 | **Missing values** — Gender (26), Employment Type (24), Net Pay (24), PAYE (19), Bank Name (15) | Replaced with "Unknown" / "Not Provided" / 0 depending on column type |
| 3 | **Inconsistent department names** — "FINANCE", "finance", "Fin", "Finance Dept" all representing Finance | Standardised using Replace Values after Trim to remove spacing issues |
| 4 | **Inconsistent gender values** — "MALE", "male", "M", "FEMALE", "female", "F" | Standardised to Male / Female only |
| 5 | **Inconsistent month formatting** — "Jan", "JAN", "jan", "1" for January | Standardised using Capitalize Each Word then Replace Values |
| 6 | **Inconsistent employment type** — "Full Time", "FULL-TIME", "FT", "fulltime" | Standardised to Full-Time / Contract / Part-Time |
| 7 | **Wrong PAYE calculations** — some figures deviated >30% from correct rate | Flagged using custom PAYE Error Flag column in Power Query |
| 8 | **Negative net pay** — 5 employees showing impossible negative values | Flagged using Net Pay Flag column — these became key Page 2 findings |
| 9 | **Zero pension deductions** — 6 employees with ₦0 pension (Pension Reform Act violation) | Flagged using Pension Compliance Flag column |
| 10 | **Salary outliers** — gross pay figures 10x the correct amount (data entry errors) | Flagged using Salary Outlier Flag — all KPIs calculated excluding these rows |

### Error Flag Columns Added in Power Query

```
PAYE Error Flag         → "⚠️ PAYE Error"      or "✅ OK"
Net Pay Flag            → "⚠️ Negative Net Pay" or "✅ OK"
Pension Compliance Flag → "⚠️ Zero Pension"     or "✅ Compliant"
Salary Outlier Flag     → "⚠️ Outlier - Check"  or "✅ OK"
```

These flags served two purposes — they were used in DAX measures to exclude invalid rows from KPI calculations, and they became the primary data source for the compliance analysis on Page 3.

---

## 📋 Column Dictionary

| Column | Description | Why It Matters |
|--------|-------------|----------------|
| **Employee ID** | Unique identifier (EMP-3001 format) | Tracks individuals without exposing personal names |
| **Department** | One of 9 departments | Enables department-level payroll and error analysis |
| **Job Role** | Specific role within department | Granular view of payroll distribution by function |
| **Job Level** | Entry / Junior / Mid / Senior / Manager | Payroll should scale logically with level |
| **Gender** | Male / Female | Enables payroll equity analysis by gender |
| **Location** | 6 Nigerian cities | Tests whether location affects payroll patterns |
| **Employment Type** | Full-Time / Contract / Part-Time | Different employment types may have different statutory obligations |
| **Bank Name** | Employee's salary bank | Operational data for payment processing |
| **Month** | Payroll month | Enables monthly trend and variance analysis |
| **Year** | 2024 | Payroll period identifier |
| **Basic Salary (₦)** | Core agreed salary | Base for all allowance and deduction calculations |
| **Housing Allowance (₦)** | 20% of basic salary | Supplementary pay for accommodation |
| **Transport Allowance (₦)** | 10% of basic salary | Supplementary pay for commuting |
| **Gross Salary (₦)** | Basic + Housing + Transport | Total before overtime |
| **Overtime Pay (₦)** | 0–15% of basic | Additional pay for extra hours |
| **Total Gross Pay (₦)** | Gross Salary + Overtime | Total earnings before deductions — primary payroll metric |
| **PAYE Tax (₦)** | Monthly income tax for FIRS | Mandatory — incorrect PAYE creates FIRS liability |
| **Pension - Employee 8% (₦)** | Employee pension contribution | Mandatory under Pension Reform Act 2014 |
| **Pension - Employer 10% (₦)** | Employer pension contribution | Company cost on top of gross salary |
| **NHF Deduction (₦)** | 2.5% of basic for housing fund | Mandatory for employees earning above ₦3,000/month |
| **NHIS Deduction (₦)** | 1.5% of gross for health insurance | National Health Insurance Scheme contribution |
| **Total Deductions (₦)** | Sum of all deductions | What's taken from gross before net pay |
| **Net Pay (₦)** | Total Gross - Total Deductions | What actually reaches the employee's bank account |
| **Payment Status** | Paid / Pending / Error | Tracks whether salary was successfully processed |
| **PAYE Error Flag** | Error flag from Power Query | Identifies incorrect PAYE deductions |

---

## 🎯 Why I Chose These KPIs

Every KPI was chosen to answer a specific question the decision maker on each page needs answered — not because it was easy to calculate.

| KPI | Page | Why I Chose It | What It Replaces |
|-----|------|----------------|-----------------|
| **Total Gross Pay** | 1 | The headline payroll cost number — everything else is measured against it | Raw salary sum which doesn't capture the full payroll picture |
| **Total Net Pay** | 1 | Shows how much of gross actually reaches employees — the gap between gross and net reveals total deduction burden | Gross pay alone which overstates what employees receive |
| **AVG Gross Pay Per Employee** | 1 | Normalises payroll spend against headcount — tells you if average pay is competitive | Total cost which is meaningless without headcount context |
| **Total Overtime Cost** | 1 | Unplanned payroll expenditure — high overtime signals structural staffing problems | Overtime buried inside gross pay where it's invisible |
| **Total Payroll Errors** | 2 | The single most urgent metric for an HR Manager — how many things are wrong this cycle | No equivalent — most payroll dashboards don't count errors at all |
| **Employees With Negative Net Pay** | 2 | Impossible in a correct payroll — these employees have been financially harmed | General error counts which don't prioritise severity |
| **Employees With Zero Pension** | 2 | Direct compliance violation — Pension Reform Act 2014 mandates 8% deduction | Generic missing values which don't flag the legal implication |
| **Total PAYE Deducted** | 3 | What the organisation has remitted to FIRS — the compliance baseline | Total tax liability which doesn't confirm what was actually deducted |
| **Total Employee Pension** | 3 | What employees have contributed toward retirement — PenCom compliance metric | Pension as a cost rather than a compliance obligation |
| **PAYE Errors Detected** | 3 | The compliance headline — how many employees have incorrect tax deductions | General error counts which don't separate compliance violations from operational errors |

---

## 🧮 How Every KPI Was Calculated

**Total Gross Pay (excluding outliers):**
```dax
Total Gross Payroll = 
CALCULATE(
    SUM('Payroll_Data'[Total Gross Pay (₦)]),
    'Payroll_Data'[Salary Outlier Flag] = "✅ OK"
)
```
*Excludes salary outlier rows — 10x data entry errors would inflate the total by millions if included.*

---

**Total Net Pay (excluding errors):**
```dax
Total Net Pay = 
CALCULATE(
    SUM('Payroll_Data'[Net Pay (₦)]),
    'Payroll_Data'[Net Pay Flag] = "✅ OK",
    'Payroll_Data'[Salary Outlier Flag] = "✅ OK"
)
```
*Excludes both negative net pay rows and outlier salary rows — only valid payments are summed.*

---

**AVG Gross Pay Per Employee:**
```dax
AVG Gross Pay Per Employee = 
CALCULATE(
    AVERAGE('Payroll_Data'[Total Gross Pay (₦)]),
    'Payroll_Data'[Salary Outlier Flag] = "✅ OK"
)
```

---

**Total Overtime Cost:**
```dax
Total Overtime Cost = 
CALCULATE(
    SUM('Payroll_Data'[Overtime Pay (₦)]),
    'Payroll_Data'[Salary Outlier Flag] = "✅ OK"
)
```

---

**Total Payroll Errors:**
```dax
Total Payroll Errors = 
CALCULATE(COUNTROWS('Payroll_Data'),
    'Payroll_Data'[PAYE Error Flag] = "⚠️ PAYE Error") +
CALCULATE(COUNTROWS('Payroll_Data'),
    'Payroll_Data'[Net Pay Flag] = "⚠️ Negative Net Pay") +
CALCULATE(COUNTROWS('Payroll_Data'),
    'Payroll_Data'[Pension Compliance Flag] = "⚠️ Zero Pension - Breach") +
CALCULATE(COUNTROWS('Payroll_Data'),
    'Payroll_Data'[Salary Outlier Flag] = "⚠️ Outlier - Check")
```
*Sums all four error types — gives the HR Manager a single headline number for the full error picture.*

---

**Employees With Negative Net Pay:**
```dax
Negative Net Pay Count = 
CALCULATE(
    COUNTROWS('Payroll_Data'),
    'Payroll_Data'[Net Pay Flag] = "⚠️ Negative Net Pay"
)
```

---

**Employees With Zero Pension:**
```dax
Zero Pension Count = 
CALCULATE(
    COUNTROWS('Payroll_Data'),
    'Payroll_Data'[Pension Compliance Flag] = "⚠️ Zero Pension - Breach"
)
```

---

**Total PAYE Deducted (valid rows only):**
```dax
Total PAYE Deducted = 
CALCULATE(
    SUM('Payroll_Data'[PAYE Tax (₦)]),
    'Payroll_Data'[PAYE Error Flag] = "✅ OK"
)
```
*Only sums PAYE from correctly calculated rows — flagged errors are excluded so the figure represents what was actually deducted correctly.*

---

**Total Employee Pension (compliant rows only):**
```dax
Total Employee Pension = 
CALCULATE(
    SUM('Payroll_Data'[Pension - Employee 8% (₦)]),
    'Payroll_Data'[Pension Compliance Flag] = "✅ Compliant"
)
```

---

**PAYE Error Count:**
```dax
PAYE Error Count = 
CALCULATE(
    COUNTROWS('Payroll_Data'),
    'Payroll_Data'[PAYE Error Flag] = "⚠️ PAYE Error"
)
```

---

**Errors by Department (used in bar chart):**
```dax
Errors by Department = 
CALCULATE(COUNTROWS('Payroll_Data'),
    'Payroll_Data'[PAYE Error Flag] = "⚠️ PAYE Error") +
CALCULATE(COUNTROWS('Payroll_Data'),
    'Payroll_Data'[Net Pay Flag] = "⚠️ Negative Net Pay") +
CALCULATE(COUNTROWS('Payroll_Data'),
    'Payroll_Data'[Pension Compliance Flag] = "⚠️ Zero Pension - Breach") +
CALCULATE(COUNTROWS('Payroll_Data'),
    'Payroll_Data'[Salary Outlier Flag] = "⚠️ Outlier - Check")
```
*Power BI applies department filter context automatically — the same measure returns each department's individual error count when used in a bar chart with Department on the Y axis.*

---

## 📐 Assumptions Made

**1. Payroll structure follows Nigerian corporate convention**
Basic salary forms the base. Housing (20%) and Transport (10%) allowances are calculated as percentages of basic — not fixed amounts. In real organisations these are often fixed figures negotiated at hire. The percentage approach was used for dataset consistency.

**2. PAYE calculation uses 2024 Nigerian tax bands**
The Consolidated Relief Allowance (CRA) formula and six tax bands reflect the current FIRS guidelines. In practice, some employers apply simplified approximations rather than the full band calculation — creating the exact type of PAYE errors flagged in this dashboard.

**3. Employer pension (10%) is a cost to the company — not a deduction from the employee**
The 10% employer contribution appears in the compliance page as a company liability, not a deduction from gross pay. The employee only sees the 8% deduction from their gross. This is the correct interpretation of the Pension Reform Act 2014.

**4. PAYE Error threshold set at 30% deviation**
A PAYE figure that deviates more than 30% from the expected rate was flagged as an error. This threshold was chosen to catch genuine miscalculations while avoiding flagging minor rounding differences. In a real payroll audit, the threshold would be defined by internal policy.

**5. Salary outlier threshold set at ₦5,000,000 monthly gross**
Any monthly gross pay above ₦5,000,000 was flagged as a potential outlier. At the highest job level (Manager) with maximum multipliers, the dataset ceiling is approximately ₦2,000,000 — making anything above ₦5M clearly a data entry error.

**6. All KPIs calculated on clean data only**
Every financial KPI measure includes filter conditions that exclude flagged error rows. This means the ₦96M total gross pay, ₦64M net pay and ₦3M PAYE figures represent clean, validated payroll — not the inflated figures that would result from including outliers and errors.

**7. Month number used for correct chronological sorting**
A Month Number column (1–12) was added in Power Query using a conditional column formula to enable correct January–December sorting on the line chart. Without this, Power BI sorts months alphabetically — April before August before December — which misrepresents payroll trends.

---

## 💼 Business Value of This Dashboard

**Decision 1 — Where is our payroll budget going?**

Without this dashboard: The CFO receives a monthly payroll total with no breakdown by department, level or trend. Finance and HR consuming the largest share goes unnoticed because nobody is comparing departments systematically.

With this dashboard: Page 1 immediately shows Finance at ₦15M and HR at ₦14.8M leading payroll spend. The monthly trend line reveals a 57% spike from ₦7M in January to ₦11M in July with no headcount increase — a red flag requiring immediate explanation. Operations leading overtime at ₦343,660 despite mid-range salaries signals understaffing disguised as productivity.

**Estimated value:** Prevents unplanned payroll budget overruns. Gives the CFO a monthly payroll health check in under 2 minutes.

---

**Decision 2 — Are employees being paid correctly?**

Without this dashboard: HR processes payroll, employees get paid, errors go unnoticed until someone complains. EMP-3099 in Finance receiving -₦838,674 net pay would be discovered only when they check their bank account — by which point trust is already broken.

With this dashboard: Page 2 surfaces all 5 negative net pay cases before anyone checks their bank account. The HR Manager can correct EMP-3099, EMP-3050 and the other three affected employees before the month ends. 81 total errors are visible, categorised and prioritised by severity.

**Estimated value:** Prevents employee trust breakdown from payroll errors. Enables proactive correction before employees are impacted.

---

**Decision 3 — Are we compliant with statutory obligations?**

Without this dashboard: The Compliance Officer has no visibility into whether PAYE deductions are correct until FIRS conducts an audit. 68 incorrect PAYE deductions and 6 zero pension contributions could accumulate across multiple months before being discovered — multiplying the penalty exposure.

With this dashboard: Page 3 shows 68 PAYE errors affecting 45% of the workforce. The Compliance Officer can submit corrected schedules to FIRS proactively — reducing penalty exposure significantly. PenCom violation risk from 6 zero pension employees is visible and actionable before it becomes a default.

**Estimated value:** Prevents FIRS audit penalties and PenCom fines that can reach 2% of total pension owed per month of default.

---

**Who this dashboard is built for:**

| Stakeholder | What They Get |
|-------------|---------------|
| **CFO / Finance Director** | Monthly payroll cost breakdown — where budget is going and why it's changing |
| **HR Manager** | A ranked list of employees with payroll errors to correct before the next run |
| **Compliance Officer** | A statutory obligations audit — PAYE, pension, NHF compliance status by department |
| **HR Director** | The full picture — cost, accuracy and compliance in one report |

---

## 📊 Dashboard Pages

### Page 1 — Where Is Our Payroll Budget Going — And Is It Under Control?
<img width="1693" height="787" alt="Payroll Budget Overview" src="https://github.com/user-attachments/assets/fca88424-c02d-46c8-975b-c4679c6e7449" />


**Decision maker:** CFO / Finance Director

**KPIs:** Headcount (150) · Total Gross Pay (₦96M) · Total Net Pay (₦64M) · AVG Gross Pay (₦646.45K) · Total Overtime Cost (₦1M)

**Key Visuals:**
- Which Department Is Consuming The Most Payroll Budget? — Finance leads at ₦15M
- Is Our Monthly Payroll Spend Consistent Or Growing? — 57% spike Jan to Jul
- How Does Overtime Cost Compare Across Departments? — Operations leads at ₦343.66K
- How Is Payroll Distributed Across Job Levels? — Manager level at ₦35M

---

### Page 2 — Are Employees Being Paid The Correct Amount Every Month?
<img width="1632" height="797" alt="Payroll acurracy analysis" src="https://github.com/user-attachments/assets/c29e6881-8bf4-433a-b24d-a87e7242b903" />


**Decision maker:** HR Manager

**KPIs:** Total Payroll Errors (81) · Employees With Negative Net Pay (5) · Employees With Zero Pension (6) · Total Salary Outliers (2) · Total Payment Pending (6)

**Key Visuals:**
- Which Employees Have Negative Net Pay This Period? — Named employee table with exact amounts
- What Types Of Errors Are Most Common? — PAYE Error at 84% of all errors
- Which Departments Have The Most Payroll Errors? — HR leads at 15
- Which Payment Status Has The Most Employees? — 95.33% Paid, 4% Pending

---

### Page 3 — Are We Fully Compliant With PAYE, Pension and Statutory Obligations?
<img width="1667" height="800" alt="Complianace analysis" src="https://github.com/user-attachments/assets/c2cde6a8-b2fd-4f3f-9b9d-9c2c3a35340a" />


**Decision maker:** Compliance Officer

**KPIs:** Total PAYE Deducted (₦3M) · Total Employee Pension (₦7M) · Total Employer Pension (₦9M) · Total NHF Deducted (₦2M) · PAYE Errors Detected (68)

**Key Visuals:**
- Are Pension Contributions Being Deducted Correctly Across Departments? — IT leads at ₦63.95K avg
- What Is The Ratio Of Gross Pay To Net Pay By Department?
- Which Departments Have Incorrect PAYE Deductions? — HR leads at 14, Finance at 12
- How Does Total Statutory Deduction Compare Across Job Levels? — Manager at ₦11M

---

## 🔍 Key Insights

| # | Finding | Business Impact |
|---|---------|-----------------|
| 1 | **Finance (₦15M) and HR (₦14.8M) consume the largest payroll budget** | High-cost departments with no productivity benchmark to justify spend |
| 2 | **Monthly payroll spiked 57% from ₦7M to ₦11M with no headcount increase** | Unplanned payroll expansion — overtime and allowance drift driving hidden cost |
| 3 | **Operations leads overtime at ₦343,660 despite mid-range salaries** | Understaffing disguised as productivity — structural vacancy problem |
| 4 | **Payroll dropped to ₦4M in June — lowest month of the year** | Possible unpaid salaries, staff on leave or data gap — requires investigation |
| 5 | **81 payroll errors found across 150 employees** | More than half of all employees potentially affected by at least one payroll issue |
| 6 | **5 employees received negative net pay — EMP-3099 at -₦838,674** | Employees financially harmed — trust broken before they checked their bank |
| 7 | **PAYE errors account for 84% of all payroll errors** | Not a general payroll problem — a specific tax calculation process failure |
| 8 | **68 of 150 employees (45%) have incorrect PAYE deductions** | Organisation is one FIRS audit away from significant back-tax liability |
| 9 | **6 employees have zero pension contributions** | Direct violation of Pension Reform Act 2014 — PenCom fines can reach 2% monthly |
| 10 | **HR has the most payroll errors at 15** | The department managing people has the most payroll inaccuracies — ironic and urgent |

---

## ✅ Recommendations

**1. Correct all 5 negative net pay cases before the next payroll run**
These employees already know something is wrong. Every day of delay erodes trust further. EMP-3099 (Finance, -₦838,674) and EMP-3050 (HR, -₦721,827) are the most urgent cases.

**2. Submit corrected PAYE schedules to FIRS immediately**
For all 68 employees with incorrect deductions. Proactive voluntary correction is treated significantly more favourably than errors discovered during an audit. Do not wait.

**3. Backdate pension contributions for the 6 zero-deduction employees**
Notify PenCom of the correction. Under the Pension Reform Act, backdated contributions must include the principal amount plus any applicable interest. Voluntary disclosure reduces penalty exposure.

**4. Commission a staffing review for Operations**
₦343,660 in overtime from a mid-range salary department signals chronic understaffing. The cost of one additional hire in Operations is likely lower than the annual overtime bill — and eliminates the burnout and productivity risk that comes with sustained overwork.

**5. Investigate the June payroll drop (₦4M vs ₦7M average)**
This could represent unpaid salaries, mass leave without pay or a data capture gap — each scenario requires a different response. Do not allow this anomaly to pass unexplained into the next budget cycle.

**6. Implement a pre-payroll validation checklist in HR and Finance**
The two highest-error departments need a mandatory verification step before payroll is processed each month. A two-hour audit prevents weeks of remediation and months of eroded employee trust.

---

## ⚠️ Limitations

**1. Synthetic dataset — not real organisational data**
All 630 records were generated using Python with intentional errors built in. While the payroll calculations follow real Nigerian statutory formulas, the findings are illustrative. No real employees were affected.

**2. PAYE error detection uses a 30% threshold approximation**
The PAYE Error Flag was triggered when the deducted PAYE deviated more than 30% from the expected rate. This is a reasonable proxy but not a definitive audit — in a real exercise, PAYE would be recalculated from scratch for every employee using exact gross figures and personal relief amounts.

**3. No prior period data for variance analysis**
The dataset covers 2024 only. Month-on-month payroll variance was visible through the line chart but no prior year comparison was possible. A real payroll audit would compare current year against prior year and against approved budget — both absent here.

**4. Employer pension not factored into total employment cost KPI**
The ₦9M employer pension contribution is a real cost to the organisation on top of the ₦96M gross pay — making true employment cost approximately ₦105M. This distinction was noted in the compliance page but not surfaced as a headline KPI on Page 1.

**5. NHF and NHIS calculations use approximations**
NHF was calculated as 2.5% of 70% of gross pay as an approximation of basic salary. NHIS was calculated at 1.5% of gross. In practice, both would be calculated on specific defined bases per the enabling legislation — minor differences would exist in real payroll processing.

**6. Payment Status field is randomly assigned**
The Paid / Pending / Error payment status was randomly generated. In a real payroll system this would reflect actual bank processing status from the payment platform. The 4% Pending rate shown is realistic but not derived from actual transaction data.

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|------|-------|
| **Power BI Desktop** | 3-page dashboard, all visualisations and interactivity |
| **DAX** | 12 custom measures for KPIs, error counts, compliance metrics and filtered aggregations |
| **Power Query** | Data cleaning — 10 issues resolved including duplicates, inconsistent naming, missing values and error flagging |
| **Microsoft Excel** | Dataset storage and initial review |
| **Python (pandas, numpy)** | Synthetic dataset generation with realistic Nigerian payroll calculations and intentional data quality issues |

---

## 🗺️ HR Analytics Portfolio Roadmap

| # | Project | Status | Business Focus |
|---|---------|--------|----------------|
| 1 | Employee Attrition & Performance | ✅ Complete | Why are people leaving? |
| 2 | Recruitment Funnel & Time-to-Hire | ✅ Complete | Where are we losing candidates? |
| 3 | Compensation Equity Analysis | ✅ Complete | Are we paying fairly? |
| 4 | Payroll Analytics & Compliance | ✅ Complete | Is our payroll accurate and compliant? |
| 5 | Workforce Planning & Headcount Forecasting | 🔄 Coming Soon | How many people will we need? |
| 6 | L&D Analytics | 🔄 Coming Soon | Is our training budget delivering results? |

---

## 👤 About Me

**Uzomah Chinemerem** — HR Analytics professional building at the intersection of people data, payroll compliance and business strategy. Currently completing NYSC service in an HR department while building a specialised HR Analytics portfolio combining Power BI dashboard development with deep HR domain expertise.

Actively pursuing:
- Google Data Analytics Professional Certificate
- Microsoft PL-300 Power BI Data Analyst Associate
- SQL for Data Analysis
- HR Analytics — Harnessing HR Data for Organisational Success (Alison)

📎 [Connect on LinkedIn]www.linkedin.com/in/uzomah-chinemerem-b4759b410


---

*This project uses a synthetic dataset generated for portfolio and educational purposes. All employee records, payroll figures and company references are fictional and do not represent any real organisation.*
