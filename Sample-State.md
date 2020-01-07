```js
{

  entities: {
              products: {[
                          {
                           id:
                           name:
                           description:
                           orders: [...orders]
                           listings: [...listings]
                          }
                         ]
                        },
              watch-list: {[watches for current user]},
              portfolio: {
                          products: { product-id: [...past-prices] },
                          historical-values: [...values]
                         }
            },

  session: { currentUserId },

  errors: {}

}
```

WIP