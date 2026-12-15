# Alteryx Order Processing (Course Project)
Monthly update of wholesale **order** and **customer** records using August 2021 data.

**Video:** [Watch walkthrough](https://youtu.be/mj1cdx3yMpc)

![Workflow 1](Order_Processing_01.png)
![Workflow 2](Order_Processing_02.png)

## Objective
- Add August orders to the existing order table
- Update the return status of new and older orders
- Refresh customer details with standardised state codes

## Inputs
| Data | Source | Records |
|---|---|---|
| Existing orders (before August) | Excel | 482,793 |
| August POS transactions | CSV | 67,792 |
| Completed returns, August | Excel | 718 |
| Existing customers | Excel | 985,857 |
| State lookup (State, State_Abbreviated) | Text Input created in workflow | US states |

## 1. Data Preparation (Select)
| Stream | Changes |
|---|---|
| Existing orders | QUANTITY, PRODUCT_PRICE → Double; ORDER_DATE → DateTime; RETURNED → Bool |
| Returns | ORDER_ID (text), RETURNED (Bool) |
| POS for orders | Removed customer columns; QUANTITY, PRODUCT_PRICE → Double; ORDER_DATE → DateTime |
| POS for customers | Removed order and product columns; renamed CUSTOMER_ID → ID |
| Existing customers | Checked data types, kept ID as text for joining |

## 2. Orders Flow
### 2.1 August orders vs returns (Join on ORDER_ID)
| Output | Meaning | Records | Action |
|---|---|---|---|
| Left | August orders not returned | 63,948 | Formula: `RETURNED = 0` (False) |
| Inner | August orders returned | 3,844 | Keep as returned |
| Right | Returns of older orders | 25 | Send to next join |

A **Union** combines Left and Inner: 67,792 August records.

### 2.2 Existing orders vs older returns (Join on ORDER_ID)
| Output | Meaning | Records |
|---|---|---|
| Left | Older orders, unchanged | 482,672 |
| Inner | Older orders returned in August | 121 |
| Right | Unmatched returns | 0 |

For the 121 rows, a Select drops the old `RETURNED` and renames `Right_RETURNED` → `RETURNED`. A **Union** restores all 482,793 older records.

### 2.3 Final output
**Union all** (older + August) = **550,585 records** → `Orders_Updated.xlsx`

## 3. Customers Flow
1. **Unique** on ID: 7,599 unique August customers (60,193 duplicates removed)
2. **Find Replace:** matches the entire `State` field and replaces it with `State_Abbreviated` (e.g. Idaho → ID)
3. **Join** with existing customers on ID:

| Output | Meaning | Records |
|---|---|---|
| Left | New customers | 0 |
| Inner | Updated with August details | 7,599 |
| Right | Unchanged customers | 978,258 |

4. **Union** (Inner + Right) = **985,857 records** → `Customers_Updated.xlsx`

## Tools Used
Input Data, Text Input, Select, Join, Formula, Union, Unique, Find Replace, Output Data, Tool Containers, Comment

## Run Result
0 errors, 0 conversion errors

*Data files are course material and are not included.*
