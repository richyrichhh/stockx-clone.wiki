# `Database Schema`

| **Column Name** | **Data Type** | **Constraints** |
|:------------|:---------:|------------:|
| **Users** | 
| `id` | integer | not null, unique |
| `username` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `e_mail` | email | not null, unique, indexed |
| `session_token` | string | not null, unique, indexed |
| `created_at` | date | not null |
| `last_updated` | date | not null |
| **Products** |
| `id` | integer | not null, unique |
| `name` | string | not null, unique, indexed |
| `description` | string | |
| `style_id` | string | not null |
| `colorway` | string | not null |
| `retail_price` | integer | not null |
| `date` | date | not null |
| **Sales** |
| `id` | integer | not null, unique |
| `buyer_id` | integer | not null |
| `seller_id` | integer | not null |
| `product_id` | integer | not null |
| `listing_id` | integer | not null, unique |
| `size` | integer | not null, *10 to avoid float |
| `date` | date | not null |
| `refunded?` | boolean | default false |
| **Orders** |
| `id` | integer | not null, unique |
| `sale_id` | integer | not null, unique, indexed |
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
| `created_at` | date | not null |
| `last_updated` | date | not null |
| **Listings** |
| `id` | integer | not null, unique |
| `product_id` | integer | not null |
| `lister_id` | integer | not null |
| `size` | string | not null, `(M/F) #.#` |
| `price` | integer | not null |
| `type` | string | not null, in: ['bid', 'ask'] |
| `active` | boolean | not null, default true |
| `sold` | boolean | not null, default false |
| `created_at` | date | not null |
| `last_updated` | date | not null|
| **Portfolio Items** |
| `id` | integer | not null, unique |
| `user_id` | integer | not null, indexed |
| `stuff_id` | integer | not null |
| `stuff_type` | string | not null, in: ['listing', 'product'] |
| `size` | integer | allow null if type is listing |
| **Watches** |
| `id` | integer | not null, unique |
| `user_id` | integer | not null |
| `product_id` | integer | not null |
| `(user_id, product_id)` | | indexed, unique |
| **Portfolio Values** |
| `id` | integer | not null, unique |
| `user_id` | integer | not null |
| `date` | date | not null |
