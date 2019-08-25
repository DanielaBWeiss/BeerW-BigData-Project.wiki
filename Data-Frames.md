Here we'll keep track of the different data frames:

## Original
The original data received by the company, this include 1 entry (row) per `order_item_id`.  
Features:
- `order_id`
- `order_time`
- `order_item_id`
- `title`
- `category_id`
- ...
- `guest_count`
- ...

## Tables
The original data shrinked to keep 1 entry (row) per `order_id`.  
Features:
- `order_id`
- `order_time`
- `total_orders` (number of items in order)
- `total_orders_category_id_X` (number of items of category X in order)
- `total_sales` (sum of all order items)
- ...
- `guest_count`
- ...