# Data issues log

| Sheet | Column | Issue | Rows affected | IDs | Treatment |
|---|---|---|---|---|---|
| FactSales | CustomerKey | Stray quote characters in key | 2 | SalesID 649, 759 | Removed non-digit characters so keys match DimCustomer |
| FactSales | QuantitySold | Missing value or text "blank" | 2 | SalesID 260, 343 | Back-solved from SalesAmount / (UnitPrice x (1 - Discount)); results were whole numbers |
| FactSales | UnitPrice | Corrupt value (6'4) | 1 | SalesID 929 | Taken from DimProduct |
| FactSales | SalesAmount | Value 0 despite quantity and price | 2 | SalesID 8159, 8160 | Recomputed as Qty x UnitPrice x (1 - Discount) |
| FactSales | SalesAmount | Missing value | 1 | SalesID 8161 | Recomputed as above |
| FactSales | SalesAmount | Spaces inside the number | 1 | SalesID 991 | Spaces removed; value agrees with the formula |
| DimProduct | ProductKey | Duplicate row | 1 | ProductKey 41 | Duplicate removed |
| DimCustomer | CustomerKey | Duplicate row | 1 | CustomerKey 15 | Duplicate removed |
| DimStore | Zone, State | Store 14 has no Zone; State and Zone look unreliable | 1 | StoreKey 14 | Not used; geography is customer Region and store City |
| FactInventory | ReceivedQty | Missing (4 empty, 2 text "blank") | 6 | - | Left empty, not imputed; excluded from receipt totals |
| FactInventory | ClosingStock | Missing | 3 | - | Left empty, not imputed; Closing_Valid = 0 excludes them from stock levels |
| FactInventory | Opening + Received vs Closing | Does not reconcile | 4,991 of 5,000 | - | Not corrected; inventory used as a snapshot and reported as a finding |
| Whole file | Cost | No cost column | - | - | No profit or margin analysis |
| Whole file | Currency | Not stated | - | - | Amounts shown without a currency symbol |

**Validation:** after cleaning, FactSales has 10,000 rows and total sales of 62,604,329.89. Pivot totals were tied to these figures and sample IDs were checked against the raw file.
