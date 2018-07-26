1. GET (single order)
   - /order/<user_id>
   - GET a single JSON object back with the proper information.
       - NOTE: This should return a nested list of all products in the order, and details for each product.
1. GET (List)
   - /order/
   - returns a list of current orders.
1. POST
   - Create a new order.
   - /order/
1. PUT
   - Edit existing order.
   - /order/<order_id>
   - All keys and fields required to edit.
1. DELETE
   - /order/<order_id>
   - Delete from the Order table and cascade where necessary.
   - Sets Foreign Key on Order products to Null.

