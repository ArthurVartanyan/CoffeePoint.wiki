POST - /api/registration - request body RegistrationUserDTO (returns UserDTO)

POST - /api/authentication (returns Map<String, String>)

RegistrationUserDTO{ firstName, lastName, middleName, login, password, checkPassword, userRole}

Map<String, String>{ login : jwt_token}