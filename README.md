# ISM4641 Course Data — Spring 2027

Public datasets for **ISM4641 Python for Business Analytics**, Spring 2027 (University of South Florida, Dr. Tim Smith).

The course's lecture notes, assignments, practice work and business cases load these files straight from GitHub:

```python
import pandas as pd
DATA_URL = "https://raw.githubusercontent.com/prof-tcsmith/4641s27-DATA/main/data"
df = pd.read_csv(f"{DATA_URL}/week05/transactions.csv")
```

**All data in this repository is synthetic.** Companies, people, transactions and measurements are fictional,
generated for teaching. Any resemblance to real businesses or persons is coincidental.

## Layout

Folder names are the data's folder names, not always the week a file is used in. Weeks 1–4 have no data files, and
a week's notebook may read from another week's folder (Week 6 reuses Week 5's GreenLeaf tables; Week 11 reads from
`week12/`). Files are never moved or renamed once the semester starts, because the notebooks depend on these URLs.

| Folder | Files |
|---|---|
| `week05/` | GreenLeaf Markets tables (`customers`, `stores`, `transactions`, `orders`, `inventory`, `employees`), monthly revenue (`jan_revenue`, `feb_revenue`, `mar_revenue`), `retail_sales`, `practice_customers`, `produce_september` |
| `week06/` | messy GreenLeaf extracts (`messy_transactions`, `messy_customers`, `messy_products`), the Q3 export case (`q3_transactions_export`, `q3_member_roster`, `q3_store_master`), `greenleaf.db` (SQLite, optional supplement) |
| `week07/` | dashboard and chart data (CloudMetrics, FreshBrew Coffee, Palmetto Power and others) |
| `week09/` | BrewRight, SwiftStay Hotels and HarborView Hotels test data |
| `week10/` | used cars, salaries, properties, buildings, acquisition targets, social-media engagement, Citrus Logistics routes |
| `week11/` | `properties_v2`, `acquisition_targets_v2`, `salary_data_v2`, BayView Realty homes |
| `week12/` | customer churn, loan defaults, TrustFirst Credit Union, Gator Financial CU |
| `week13/` | card-transaction fraud, StormShield Insurance claims |

© Dr. Tim Smith, 2027. Provided for educational use in ISM4641.
