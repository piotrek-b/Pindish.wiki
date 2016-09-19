#JSONs - from App to Server.

##1. Register user BO.
    {
         "login" : "test",
         "password": "test",
         "mail": "test"
    }

##2. Login user BO
    {
         "login" : "test",
         "password": "test"
    }


##3. Get all users recipes BO.
    {
        "userId" : 123
    }

##4. Add recipe to a single user
    {
        "title" : "test",
        "description" : "test",
        "link" : "test",
        "image" : "test",
        "ingredients": "test",
        "userId" : 123
    }

##5. Add note to a single recipe
    {
        "positionX" : 22,
        "positionY" : 22,
        "noteSchemeId" : 123,
        "recipeId" : 123
    }
