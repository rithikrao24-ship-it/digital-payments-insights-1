# Tableau Calculated Fields — Quick Reference

Create each calculation in the data source that contains its referenced fields.

## FactTransactionsByDistrict
**Total Transactions**
```tableau
SUM([trans_counts])
```
**Total Transaction Value**
```tableau
SUM([amount])
```
**Average Transaction Value**
```tableau
SUM([amount]) / SUM([trans_counts])
```
**YoY Transaction Growth %** (requires a complete quarterly sequence in the view)
```tableau
(SUM([trans_counts]) - LOOKUP(SUM([trans_counts]), -4))
/
ABS(LOOKUP(SUM([trans_counts]), -4))
```

## FactUsersByDistrict
**Registered Users**
```tableau
SUM([registered_user_counts])
```

## FactTransactionsByType
**Transactions by Type**
```tableau
SUM([trans_counts])
```
**Transaction Value by Type**
```tableau
SUM([amount])
```

## FactUsersByBrand
**Users by Device Brand**
```tableau
SUM([user_counts])
```

## FactTopTransactions
**Top District Transactions**
```tableau
SUM([trans_counts])
```
**Top District Transaction Value**
```tableau
SUM([amount])
```

Remember: don't combine these fact measures in a single worksheet unless you deliberately model the sources and verify the aggregation.
