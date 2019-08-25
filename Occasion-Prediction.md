# Occasion
This is our focus for the start, some of the features we think are most relevant are:
- `title` - what has been served (we'll have to use some model/dictionary for information extraction since this feature is hard to learn from)
- `category_id` - type of food that has been served
- `beer_volume` - volume of beer poured
- `item_qty` - amount of items for the specified dish
- `sales_before/inc_tax` - total order sale price
- `guest_count` - super important, yet cannot be trusted
- `bar_type` - bar/pub, restaurant etc.

## Steps

### `guest_count`
#### Filtering
Since the `guest_count` feature isn't always accurate, we'll start by filtering out untrusted entries / bars.  
Suspicious entries of `guest_count` are on the one hand, of values = 0/1, or on the other hand, of very large values with no correlation with the table actual orders (look at the min/max/mean/std/median values).

#### Classification
As a second step, if found too many untrusted entries for `guest_count`, we'll have to come up with a heuristic for calculating the "true" `guest_count`.
Start with replacing 0s & 1s & any other suspicious value with `UNK`, then use the heuristic to impute the feature.