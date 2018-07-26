1. GET (Single Item)
   - /category/<id>
   - returns a JSON object with a single product
1. GET (List)
   - User should be able to GET a list, and GET a single item.
   - returns an array of objects
1. POST
   - Create a new product
   - /category/
1. PUT
   - Edit an existing product
   - /category/<id>
   - All keys are required when editing
1. DELETE
   - Safe cascade delete from intersection table
   - /category/<id>