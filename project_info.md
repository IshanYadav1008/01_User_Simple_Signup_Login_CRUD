#                             User Basic Website
#                             ==================

* Hum Basic User website banayenge or iske liye sbse pehle hum Planning krenge
  ki hume isme kya-kya banana hai:

1. User signup/login banana hai.

2. User CRUD banana hai with its basic information.

================================================================================

1. "user_basic_website" folder ko Node Project banane ke liye hum ye command
   run krenge:

Command:
--------
npm init

<------------------------------------------------------------------------------>

2. Ab hume apne project mai Express ko install krenge kyuki isi ki help se
   hum server banayenge:

Command:
--------
npm i express

<------------------------------------------------------------------------------>

3. Ab hum server.js file banayenge, isme server related configuration krenge:

user_basic_website ==> new file ==> server.js

* Ab hum "user_crud_project" se itna code copy krke yha server.js file mai 
  paste kr lenge toh hmara server run karne lagega:

COPY CODE:
----------
const express = require ('express')
const app     = express()

app.listen(3000, () => {
    console.log('Listening on port 3000')
})

* Ab hum es command se apne project mai server ko start kr payenge.

Command:
--------
node server.js

<------------------------------------------------------------------------------>

4. Ab hum 'nodemon' ko bhi install kr lenge jisse project mai real time changes
   hote rahe or hume baar-baar server restart naa karna pade:

Command:
--------
npm i nodemon

<------------------------------------------------------------------------------>

5. Ab hum lodash library ko install krenge:

Command:
--------
npm i lodash

<------------------------------------------------------------------------------>

6. Ab hum 'db.js' file banayenge or isme Node.js server or Database server 
   ke beech connection setup karwayenge:

USER_CRUD ==> new file ==> db.js 

<------------------------------------------------------------------------------>

7. Ab hum mongoose ko install krenge, node.js server or database server ke
   beech connection setup karne ke liye:

Command:
--------
=> npm i mongoose

* Ab hum "user_crud_project" se db.js file ka as it is code copy krke apni
  db.js file mai paste kar denge.

<------------------------------------------------------------------------------>

8. Now create .env file or jo bhi sensitive information hoti hai use hum
   es file ke andar rakhte hai or es file ko hum GitHub pr push nahi krte
   hai.

* Ab pehle hum 'dotenv' ko install krenge:
------------------------------------------

Node Command:
-------------
=> npm i dotenv

* Ab hum ek file banayenge jiska naam hoga '.env':
--------------------------------------------------

=> new file => .env 

* Ab hum "user_crud_project" se .env file ka code as it is copy krke apni
  .env file mai paste kar denge or apne project ke according usme changes 
  kar denge.

* or server.js file mai ye lines add kr denge:

CODE:
-----
require('dotenv').config();
const PORT = process.env.PORT || 3000
const db      = require('./db') 

<------------------------------------------------------------------------------>

9. Ab hum models folder banayenge or isme 'User.js' file banayenge:

New Folder => models => new file => User.js

<------------------------------------------------------------------------------>

10. Ab hum 'body-parser' ko apne project mai install krenge:

Command:
--------
==> npm i body-parser

* Ab hum ye 2 lines ko server.js file mai add kr denge jisse ki hum
 ' body-parser' ko use kr sake.

CODE:
-----
const bodyParser = require('body-parser');
app.use(bodyParser.json());  // req.body

<------------------------------------------------------------------------------>

11. Adding Git for project Versoning:

Command:
--------
==> git init

<------------------------------------------------------------------------------>

12. Ab hume API's banana hai or uske liye hum banayenge 'routes' folder:

New Folder => routes => new file => userRoutes.js

<------------------------------------------------------------------------------>

#                                User signup
#                                -----------

13. Hum user signup ka code likhenge or user ko simply signup karwayenge
    bina kisi middleware ke like JWT or Auth:

New Folder => routes => new file => userRoutes.js

* Hum ab POSTMAN pr jayenge or signup krenge:

POST --> http://localhost:3000/user/signup --> Body --> raw --> JSON -->

{
    "name"              : "Ishan",
    "age"               : 27,
    "mobile"            : "8989889898",
    "email"             : "ishan@gmail.com",
    "address"           : "NNN, PPP Street, GGG City",
    "username"          : "ishan",
    "password"          : "12345"
}

--> Send

O/P:
----
{
    "response": {
        "name": "Ishan",
        "age": 27,
        "mobile": "8989889898",
        "email": "ishan@gmail.com",
        "address": "NNN, PPP Street, GGG City",
        "username": "ishan",
        "password": "12345",
        "_id": "694004ba2dfe079276bef2d7",
        "__v": 0
    },
    "message": "Signup successful"
}

<------------------------------------------------------------------------------>

#                                User login
#                                ----------

14. Hum user login ka code likhenge or user ko simply login karwayenge
    bina kisi middleware ke like JWT or Auth or ye user ke username or
    password ko match krte hue use login karwayenge:

* Hum ab POSTMAN pr jayenge or login krenge:

POST --> http://localhost:3000/user/login --> Body --> raw --> JSON -->

{
    "username": "ishan",
    "password": "12345"
}

O/P:
----
{
    "message": "Login successful",
    "user": {
        "id": "694004ba2dfe079276bef2d7",
        "username": "ishan"
    }
}

<------------------------------------------------------------------------------>

#                             Find all users
#                             --------------

15. Ab hum sabhi users ko find karne ki api likhenge:

GET --> http://localhost:3000/user --> Send

<------------------------------------------------------------------------------>

16. Ab hum particular user ko GET krenge by using its '.id'

GET --> http://localhost:3000/user/profile/yha jis user ki info chyiae uski id do 

    --> Send

<------------------------------------------------------------------------------>

17. User ko update karna hai means uski informations.

PUT --> http://localhost:3000/user/yha jis user ki info update krna hai uski id do 

    --> Body --> raw --> JSON --> 

{
        "name": "Ishan Yadav",
        "age": 26
}

--> Send

<------------------------------------------------------------------------------>

18. Ab User ko delete karna hai.

DELETE --> http://localhost:3000/user/yha jis user ko delete krna hai uski id do 

       --> Send

<------------------------------------------------------------------------------>

19. Ab hum .gitignore naam se file banayenge or isme un files ka path add
    krenge jinhe hum github pr push nhi karna chahte:

    .gitignore mai jo bhi files hoti hai unhe git track nahi karta. Toh hum 
    en 2-files ka path add kr denge: 'node_modules/' or '.env'.

<------------------------------------------------------------------------------>

20. Ab hum hume project ko GitHub pr push karna hai, toh uske liye kch steps:

    Toh ye hum apne "Node_By_Hello_World" waale project mai "09_Hoisting_Server_Git_GitHub"
    folder mai "02_About_GitHub.md" file mai jaa kar stepa ko follow kar lenge.