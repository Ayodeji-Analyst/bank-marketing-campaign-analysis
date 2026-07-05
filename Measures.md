# DAX Measures

This document contains the DAX measures used to build the Bank Marketing Campaign Performance Dashboard in Microsoft Power BI.

---

## Total Customers

```DAX
Total Customers =
COUNTROWS('bank')
```

---

## Total Deposits

```DAX
Total Deposits =
CALCULATE(
    COUNTROWS('bank'),
    'bank'[deposit] = "yes"
)
```

---

## Deposit Rate

```DAX
Deposit Rate =
DIVIDE(
    [Total Deposits],
    [Total Customers],
    0
)
```

---

## Average Balance

```DAX
Average Balance =
AVERAGE('bank'[balance])
```

---

## Average Call Duration

```DAX
Average Call Duration =
AVERAGE('bank'[duration])
```

---

## Age Group (Calculated Column)

```DAX
Age Group =
SWITCH(
    TRUE(),
    'bank'[age] <= 17, "Under 18",
    'bank'[age] <= 25, "Young Adult",
    'bank'[age] <= 45, "Adult",
    'bank'[age] <= 60, "Mature",
    'bank'[age] <= 75, "Senior",
    "Elderly"
)
```

---

## Balance Category (Calculated Column)

```DAX
Balance Category =
SWITCH(
    TRUE(),
    'bank'[balance] < 0, "Negative Balance",
    'bank'[balance] <= 1000, "Low Balance",
    'bank'[balance] <= 5000, "Medium Balance",
    "High Balance"
)
```
