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
| `date` | date | not null |
| `refunded?` | boolean | default false |
| **Listings** |
| `id` | integer | not null, unique |
| `product_id` | integer | not null |
| `lister_id` | integer | not null |
| `price` | integer | not null, in cents to avoid float |
| `type` | string | not null, in: ['bid', 'ask'] |
| `created-at` | date | not null |
| `last-updated` | date | not null|
| **Watches** |
| `id` | integer | not null, unique |
| `user_id` | integer | not null |
| `product_id` | integer | not null |
| `(user_id, product_id)` | | indexed, unique |
