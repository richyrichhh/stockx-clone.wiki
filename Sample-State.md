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
              watch-list: {[...current_user.watches]},
              portfolio: {
                          products: { product-id: [...past prices] },
                          historical-values: [...values]
                         }
            },

  session: { currentUserId },

  errors: {}

}
```

WIP