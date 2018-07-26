1. GET (Single Item)
   - /category/<category_id>
   - returns a JSON object with a single category
1. GET (List)
   - /category/
   - returns a list of categories as an array of objects
1. POST
   - Create a new product
   - /category/
1. PUT
   - Edit an existing product
   - /category/<id>
   - All keys are required when editing
1. DELETE
   - /category/<id>
   - Deletes from Category table
   - Sets Foreign Key of deleted category on products to NULL