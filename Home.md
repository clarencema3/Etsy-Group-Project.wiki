# Example Redux State

```javascript

redux_store ={
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
   },
   products: {
       1: {
         id: 1,
         productName: "product1",
         description: "description1",
         price: "100",
         previewImg: "test.png",
         seller_id: 1,
         stock: 5
      },
   },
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
   categories:{
       1: {
         id: 1,
         categoryName: "category1",
         description: "very nice stuff"
      },
   },
   shopping carts:{
       1: {
         id: 1,
         user_id: 1,
         product_id: 1,
         quantity: 5
      },
   }
   session: {
      user: {
         id: 1,
         name: 'Demo'
      }
   },
   orders:{
      1: {
         user_id:1,
         items: []
      }
   }
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```
