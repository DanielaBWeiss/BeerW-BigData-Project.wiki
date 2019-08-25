#### `title`
- Clean all relevant punctuations
- Remove anything that contains the words: "takeout" / "pickup", etc.

#### `sales_before_tax`
- Drop tables with value of 0

#### `guest_count`
- Drop tables with value of 0
- Drop tables with low/high value which is uncorrelated with the table's "behavior"
- Drop bars with median of 0
- Remove anything else that does not make sense (table "resolution")