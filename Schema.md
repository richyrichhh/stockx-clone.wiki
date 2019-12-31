# `Database Schema`

| **Column Name** | **Data Type** | **Constraints** |
|:------------|:---------:|------------:|
| **Users** | 
| `id` | integer | not null, unique |
| `username` | string | not null, unique, indexed |
| `password-digest` | string | not null |
| `e-mail` | email | not null, unique, indexed |
| `session-token` | string | not null, unique, indexed |
| `created-at` | date | not null |
| `last-updated` | date | not null |
| **Products** |
| `id` | integer | not null, unique |
| `name` | string | not null, unique, indexed |
| `description` | string | |
| `style-id` | string | not null |
| `colorway` | string | not null |
| `tags` | string | not null |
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
| `date-shipped-by-seller` | date | allow null |
| `seller-shipping-number` | string | allow null |
| `date-received-by-checker` | date | allow null |
| `date-shipped-by-checker` | date | allow null |
| `buyer-shipping-number` | string | allow null |
| `date-received-by-buyer` | date | allow null |
| `buyer-address` | string | not null |
| `seller-address` | string | not null |
| `notes` | text | allow null |
| `created-at` | date | not null |
| `last-updated` | date | not null |
| **Listings** |
| `id` | integer | not null, unique |
| `product_id` | integer | not null |
| `lister_id` | integer | not null |
| `size` | integer | not null, *10 to avoid float |
| `price` | integer | not null, in cents to avoid float |
| `type` | string | not null, in: ['bid', 'ask'] |
| `active` | boolean | not null, default true |
| `created-at` | date | not null |
| `last-updated` | date | not null|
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
