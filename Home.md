**HTTP Request guideline**
--------------------
All request will handled by this endpoint : http://localhost:3000

For user route ;

GET   '/'  => will come arrays, look at routes/index.js   

GET   '/user/login'  

POST  '/user/login | params, username and password'  => will come req.user object for logged in user

GET   '/user/register' 

POST  '/user/register | => look at routes/user.js   

GET   '/user/logout'  delete req.user so there will be no user in system

|   	|   	|   	|   	|   	|
|---	|---	|---	|---	|---	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
 

