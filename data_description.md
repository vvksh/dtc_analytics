# Running Apparel Brand Data Dictionary

This dataset simulates a DTC running apparel brand (similar to Bandit Running) with a membership program and marathon popup spikes.

## Tables

### 1. [customers.csv](file:///Users/viveks/contextflo/demo_running_apparel/customers.csv)
Contains customer profile and acquisition data.
| Column | Description |
| :--- | :--- |
| `id` | Unique identifier for the customer. |
| `email` | Customer email address. |
| `first_name` | First name. |
| `last_name` | Last name. |
| `city` | City of residence. |
| `state` | State of residence. |
| `created_at` | Account creation timestamp. |
| `acquisition_source` | How the customer was acquired (e.g., `organic`, `marathon_popup`). |

### 2. [membership_subscriptions.csv](file:///Users/viveks/contextflo/demo_running_apparel/membership_subscriptions.csv)
Details of the paid membership program ($125/year).
| Column | Description |
| :--- | :--- |
| `id` | Subscription ID. |
| `customer_id` | Foreign key to `customers.id`. |
| `plan_name` | Name of the plan (all `annual`). |
| `price` | Annual cost ($125.00). |
| `started_at` | When the membership started. |
| `cancelled_at` | When the membership was cancelled (nullable). |
| `status` | Current status (`active` or `cancelled`). |

### 3. [products.csv](file:///Users/viveks/contextflo/demo_running_apparel/products.csv)
Inventory items in various running apparel categories.
| Column | Description |
| :--- | :--- |
| `id` | Unique identifier for the product. |
| `name` | Descriptive name of the product. |
| `category` | Product category (e.g., `socks`, `singlets`). |
| `price` | Retail price in USD. |
| `sku` | Stock Keeping Unit identifier. |

### 4. [orders.csv](file:///Users/viveks/contextflo/demo_running_apparel/orders.csv)
Transaction history across online, retail, and popup channels.
| Column | Description |
| :--- | :--- |
| `id` | Order ID. |
| `customer_id` | Foreign key to `customers.id`. |
| `order_number` | Human-readable order number. |
| `total_amount` | Final total after discounts. |
| `discount_amount` | Amount discounted (10% for active members). |
| `subtotal_amount` | Subtotal before discounts. |
| `created_at` | Transaction timestamp. |
| `channel` | Sales channel (`online`, `retail_store`, `popup`). |

### 5. [order_items.csv](file:///Users/viveks/contextflo/demo_running_apparel/order_items.csv)
Line items for each order.
| Column | Description |
| :--- | :--- |
| `id` | Line item ID. |
| `order_id` | Foreign key to `orders.id`. |
| `product_id` | Foreign key to `products.id`. |
| `quantity` | Number of items purchased. |
| `unit_price` | Price per unit. |
| `total_price` | Line item total (quantity * unit_price). |

### 6. [returns.csv](file:///Users/viveks/contextflo/demo_running_apparel/returns.csv)
Customer returns and reasons.
| Column | Description |
| :--- | :--- |
| `id` | Return identifier. |
| `order_id` | Foreign key to `orders.id`. |
| `reason` | Reason for return (e.g., `wrong_size`). |
| `created_at` | Timestamp when the return was initiated. |

### 7. [inventory_snapshots.csv](file:///Users/viveks/contextflo/demo_running_apparel/inventory_snapshots.csv)
Monthly stock levels for each product.
| Column | Description |
| :--- | :--- |
| `id` | Snapshot record ID. |
| `product_id` | Foreign key to `products.id`. |
| `snapshot_date` | Date of the stock snapshot (1st of month). |
| `quantity_on_hand` | Units available in the warehouse. |
| `quantity_reserved` | Units allocated to pending orders. |

