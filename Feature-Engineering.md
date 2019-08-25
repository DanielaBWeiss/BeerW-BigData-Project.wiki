Create new features out of the existing:

#### `title`
The title feature can be used to create new categories:
- Starter
- Sharable
- Dessert
- Platter
- ...

Also:
- Small / Medium / Large dish

And:
- `kids_dish` (boolean)

#### `beer_volume`
Categorize into:
- A lot
- Moderate
- Little

#### `sales_...`
Number of order items that fall under the following:
- Small price range: 0-10
- Mid price range: 10-20
- Expensive: 20+

#### `beer_brand_id`
Categorize beers into:
- Cheap
- Moderate
- Expensive

#### `order_time`
Create the following:
- `day_of_week` (Monday through Sunday)
- `period_of_day` (breakfast, lunch, afternoon, dinner, hangout, night)
- `is_weekend` (boolean)
- `happy_hour` (having both `order_time_start` & `order_time_close` would help here greatly)

Some occasions occur more often on specific times.