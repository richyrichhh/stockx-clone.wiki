# `Database Schema`

| **Column Name** | **Data Type** | **Constraints** |
|:------------|:---------:|------------:|
| **Users** | 
| `id` | integer | not null, unique, primary key |
| `username` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `e_mail` | email | not null, unique, indexed |
| `session_token` | string | not null, unique, indexed |
| `created_at` | date | not null |
| `last_updated` | date | not null |

| **Column Name** | **Data Type** | **Constraints** |
|:------------|:---------:|------------:|
| **Products** |
| `id` | integer | not null, unique, primary key |
| `name` | string | not null, unique, indexed |
| `description` | string | |
| `style_code` | string | not null |
| `colorway` | string | not null |
| `retail_price` | integer | not null |
| `date` | date | not null |

| **Column Name** | **Data Type** | **Constraints** |
|:------------|:---------:|------------:|
| **Sales** |
| `id` | integer | not null, unique, primary key |
| `order_id` | integer | not null, unique, indexed foreign key -> orders |
| `product_id` | integer | not null foreign key -> products |
| `listing_id` | integer | not null, unique, foreign key -> listings |
| `size` | string | not null, `(M/F) #.#` |
| `date` | date | not null |
| `refunded?` | boolean | default false |

| **Column Name** | **Data Type** | **Constraints** |
|:------------|:---------:|------------:|
| **Orders** |
| `id` | integer | not null, unique, primary key |
| `buyer_id` | integer | not null, unique, foreign_key -> users |
| `seller_id` | integer | not null, unique, foreign_key -> users |
| `card_number` | integer | not null, disabled |
| `card_date` | date | not null, disabled |
| `card_cvc` | integer | not null, disabled |
| `buyer_name` | string | not null |
| `buyer_address` | string | not null |
| `date_shipped_by_seller` | date | allow null |
| `seller_tracking_number` | string | allow null |
| `date_received_by_checker` | date | allow null |
| `date_shipped_by_checker` | date | allow null |
| `buyer_tracking_number` | string | allow null |
| `date_received_by_buyer` | date | allow null |
| `buyer_address` | string | not null |
| `seller_address` | string | not null |
| `notes` | text | allow null |
| `complete` | boolean | not null, default false |
| `created_at` | date | not null |
| `last_updated` | date | not null |

| **Column Name** | **Data Type** | **Constraints** |
|:------------|:---------:|------------:|
| **Listings** |
| `id` | integer | not null, unique, primary key |
| `product_id` | integer | not null, foreign key -> products |
| `lister_id` | integer | not null, foreign key -> users |
| `size` | string | not null, `(M/F) #.#` |
| `price` | real | not null |
| `type` | string | not null, in: ['bid', 'ask'] |
| `active` | boolean | not null, default true |
| `sold` | boolean | not null, default false |
| `created_at` | date | not null |
| `last_updated` | date | not null|

| **Column Name** | **Data Type** | **Constraints** |
|:------------|:---------:|------------:|
| **Portfolio Items** |
| `id` | integer | not null, unique, primary key |
| `user_id` | integer | not null, indexed, foreign key -> users |
| `product_id` | integer | not null, foreign key -> products|
| `size` | string | `(M/F) #.#` |

| **Column Name** | **Data Type** | **Constraints** |
|:------------|:---------:|------------:|
| **Watches** |
| `id` | integer | not null, unique, primary key |
| `user_id` | integer | not null, foreign key -> users |
| `product_id` | integer | not null, foreign key -> products |
| `(user_id, product_id)` | | indexed, unique |

| **Column Name** | **Data Type** | **Constraints** |
|:------------|:---------:|------------:|
| **Portfolio Values** |
| `id` | integer | not null, unique, primary key |
| `user_id` | integer | not null, foreign key -> users |
| `date` | date | not null |
| `price` | real | not null |