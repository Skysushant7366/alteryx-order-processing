# Alteryx Order Processing (Course Project)
Update order and customer records with August 2021 data.

## Workflow
![Workflow 1](Order_Processing_01.png)
![Workflow 2](Order_Processing_02.png)

## Steps
- **Orders:** Join orders, POS and returns → mark unreturned August orders RETURNED = 0 → Union
- **Customers:** Unique August customers → replace state names with abbreviations → Join with existing customers → Union

**Tools:** Select, Join, Union, Formula, Unique, Find Replace

**Outputs:** Orders_Updated.xlsx, Customers_Updated.xlsx

**Video:** [Watch walkthrough](https://youtu.be/mj1cdx3yMpc)

*Data files are course material and are not included.*
