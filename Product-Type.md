1. GET (Single Item)
   - /product/<id>
   - returns a JSON object with a single product
1. GET (List)
   - User should be able to GET a list, and GET a single item.
   - returns an array of objects
1. POST
   - Create a new product
   - /product/
1. PUT
   - Edit an existing product
   - /product/<id>
   - All keys are required when editing
1. DELETE
   - Safe cascade delete from intersection table
   - /product/<id>