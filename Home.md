# Example Redux State

```javascript

redux_store ={
   session: {
      user: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
   },
   products: {
       1: {
         id: 1,
         product_name: "product1",
         description: "description1",
         price: "100",
         preview_img: "test.png",
         seller_id: 1,
         stock: 5
         comments/reviews: {
            1: {
            id: 1,
            user_id: 1,
            product_id: 1,
            rating: 5,
            comment: "great quality",
            timestamp: "today's date"
           },
         },
      },
   },
   cart:{
       1[product_id]: {
         id: 1,
         user_id: 1,
         product_id: 1,
         quantity: 5
      },
   }
   orders:{
      1: {
         user_id:1,
         items: {
            1[product_id]: {
               id: 1,
               user_id: 1,
               product_id: 1,
               quantity: 5
            }
         }
      }
   }
```
