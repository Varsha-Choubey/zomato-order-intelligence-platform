## Data Dictionary

### orders.csv

The `orders.csv` file contains order-level information, including
customer details, restaurant details, order values, delivery information,
and cancellation status.

| Column Name | Data Type | Description |
|---|---|---|
| order_id | Integer | Unique identifier for each order. |
| customer_id | Integer | Unique identifier of the customer who placed the order. |
| restaurant_id | Integer | Unique identifier of the restaurant receiving the order. |
| city | String | City where the order was placed. |
| order_ts | Datetime | Date and time when the order was placed. |
| order_value_inr | Float | Total order value in Indian Rupees. |
| items | Integer | Number of items in the order. |
| distance_km | Float | Delivery distance in kilometres. |
| prep_time_min | Float | Restaurant food preparation time in minutes. |
| rider_load | Integer | Number of orders assigned to the delivery rider. |
| weather | String | Weather condition during delivery. |
| delivery_time_min | Float | Total delivery time in minutes. |
| cancelled | Integer | Indicates whether the order was cancelled (1 = Yes, 0 = No). |
| payment_mode | String | Payment method used for the order. |
| refund_issued | Integer | Indicates whether a refund was issued (1 = Yes, 0 = No). |


### Other Data Files

- `restaurants.csv` – Contains restaurant information such as restaurant IDs and locations.
- `customers.csv` – Contains customer-level information.
- `anomaly_truth.csv` – Contains ground-truth labels for deliberately introduced anomalies.
- `interactions.csv` – Contains customer interaction and activity records.
- `tickets.csv` – Contains customer support ticket information.
- `help_center.json` – Contains help-center articles used by the support assistant.
- `golden_set.json` – Contains predefined questions and expected answers for evaluating the support assistant.