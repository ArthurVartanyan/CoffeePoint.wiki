# CoffeePlaceController

POST - _/api/coffee-places_ - request body `CreateCoffeePlaceDTO` (returns ID)

GET - _/api/coffee-places/{id}_ (returns ID)

DELETE - _/api/coffee-places/{id}_ (returns nothing)

`CreateCoffeePlaceDTO { placeName, latitude, longitude, aboutPlace }`


# UserController

POST - _/api/registration_ - request body _RegistrationUserDTO_ (returns UserDTO)

POST - _/api/authentication_ (returns Map<String, String>)

`RegistrationUserDTO{ firstName, lastName, middleName, login, password, checkPassword, userRole}`

`Map<String, String>{ login : jwt_token}`

# Other controllers and api

Now `Swagger` has been added to the project. 

Link: `http://localhost:8085/swagger-ui.html`