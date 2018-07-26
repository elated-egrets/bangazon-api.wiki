Behavior of Users

1. GET (single user)
   - /users/<user_id>
   - sends back: 
     JSON object: id, first_name, last_name, date_created, active, password, email

1. GET (list of all users)
   - [#11](https://github.com/elated-egrets/bangazon-api/projects/2#card-11583296) On querying for users who have never made a purchase
   - /users/
   - sends back: returns an array of JSON objects
1. POST
   - /users/
   - creates a new user
1. PUT
   - /users/<user_id>
   - all fields are required: first_name, last_name, password, email


