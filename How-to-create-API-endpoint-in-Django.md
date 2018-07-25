What Riley told Johnny that one time during school

1. Create new branch (initials_endpoint)
1. Head to app/models
1. Create new file for your endpoint models
   - Ex. Api/models/user_model.py
1. Create model
   - Ex.[Category Model](https://github.com/elated-egrets/bangazon-api/blob/master/Api/models/category_model.py)
1. In Api/models/__init__.py, import the module:
   - from .
1. Head to app/serializer
1. Create a new file for endpoint serializer
   - Ex. Api/serializers/user_serializer/py
1. Create serializer
   - Ex. [category serializer](https://github.com/elated-egrets/bangazon-api/blob/master/Api/serializers/category_serializer.py)
1. Head to app/views
1. Create a new file for endpoint views
   - Ex. Api/views/user_views.py
1. Create view
   - Ex. [Views](https://github.com/elated-egrets/bangazon-api/blob/master/Api/views/category_view.py)
1. Head to Api/url.py
1. Add your url
   - Ex. `router.register('category', Category_Viewset, base_name='Category')`
