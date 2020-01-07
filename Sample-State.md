```js
{

  entities: {
              products: {[
                          {
                           id: #,
                           name: #,
                           description: #,
                           orders: [...orderIds],
                           listings: [...listingIds],
                           pastSales: [thisProduct.sales.map(sale => sale.price)]
                          }
                        ]},
              listings: {[
                          {
                           id: #,
                           productId: #,
                           price: #,
                           type: in: [bid, ask]
                          }
                        ]},
              orders: {[
                        {
                         id: #,
                         productId: #,
                         notes: "",
                         complete: in: [true, false]
                        }
                      ]}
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