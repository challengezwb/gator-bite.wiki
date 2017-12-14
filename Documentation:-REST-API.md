# REST API 
All the routers to server api has been proxy, see "proxy-conf.json"
## Contents
### Authentication API
  * [User Registration API](#user-registration-api)
  * [Restaurant Registration API](#restaurant-registration-api)
  * [User Login API](#user-login-api)
  * [Restaurant Login API](#restaurant-login-api) 
### User CRUD API
  * [User Profile CRUD API](#user-profile-crud-api)
### Restaurant CRUD API
  * [Restaurant Profile CRUD API](#restaurant-profile-crud-api)
  * [Restaurant Menu CRUD API](#restaurant-menu-crud-api)
### Order API
  * [Get All Restaurants API](#get-all-restaurants-api)
  * [Get Single Restaurant API](#get-single-restaurant-api)
  * [Order Submit API](#order-submit-api)
  * [Restaurant Get All Orders API](#restaurant-get-all-orders-api)
  * [User Get All Orders API](#user-get-all-orders-api)
## Authentication API
After login, the server will generate a token and send back for further authentication
### User Registration API
#### Target URL
```
serverURL: /api/register
```  
#### Fields
| Element Name  |        Description         | Type   |
| ------------- |:--------------------------:| ------:|
| id            | ID for new user            | String |
| hash          | Hashed password            | String |
| email         | User's email Address       | String |
| username      | User's name                | String |
| address       | User's address information | String |
| payment       | User's payment information | String |

#### Request
Method: `Post`

#### Response
Success: 200, return json with a User class and a token
```
{
    "_id": {
        "$oid": "5a1ceddb48cb17cb6e25f63a"
    },
    "hash": "$2a$10$ntWyLaVnPcDvmLfKZ0DZee/vX38ZZm0IcvLU.yoRxhhpU.J4VeDte",
    "email": "usertest@gmail.com",
    "username": "angelo931018",
    "__v": 0,
    "address": "3527 SW  Apt 1832,,Gainesville,FL,32607",
    "payment": "Yinan Zhang,2313,1231,1231,1233,March,2023,111"
}
```
Err: 400
### Restaurant Registration API
#### Target URL
```
serverURL: /api/registerRes
```  
#### Fields
| Element Name  |        Description             | Type   |
| ------------- |:------------------------------:| ------:|
| id            | ID for new Restaurant          | String |
| hash          | Hashed password                | String |
| email         | Restaurant's email Address     | String |
| username      | Restaurant name                | String |
| address       | User's address information     | String |
| picture       | Picture of the restaurant      | String |
| type          | Type of the restaurant         | String |
| delivery_fee  | Delivery fee of the restaurant | Number |
| menu          | Menu of the restaurant         | Object |

#### Request
Method: `Post`

#### Response
Success: 200, return json with a Restaurant class and a token
```
{
    "_id": {
        "$oid": "5a1db7ec399490d5c64c7658"
    },
    "hash": "$2a$10$rw/iM6OcqjXFdOa45iC1Pugcz/xLa.bY2X.JzRVCzefkod.l/0/ZS",
    "email": "szechuanpalace@gatorbite.com",
    "username": "Szechuan Palace",
    "picture": "http://kreations.kaptainmyke.com/cp/cpimg/headers/szechuanpalace.png",
    "delivery_fee": 3,
    "type": "Chinese",
    "menu": [],
    "address": "2028 SW 34th St,,Gainesville,FL,32608",
    "__v": 2
}
```
Err: 400
### User Login API
#### Target URL
```
serverURL: /api/login
```  
#### Fields
| Element Name  |        Description         | Type   |
| ------------- |:--------------------------:| ------:|
| id            | ID of the user             | String |
| hash          | Hashed password            | String |
| email         | User's email Address       | String |
| username      | User's name                | String |
| address       | User's address information | String |
| payment       | User's payment information | String |

#### Request
Method: `Post`

#### Response
Success: 200, return json with a User class and a token
```
{
    "_id": {
        "$oid": "5a1ceddb48cb17cb6e25f63a"
    },
    "hash": "$2a$10$ntWyLaVnPcDvmLfKZ0DZee/vX38ZZm0IcvLU.yoRxhhpU.J4VeDte",
    "email": "usertest@gmail.com",
    "username": "angelo931018",
    "__v": 0,
    "address": "3527 SW  Apt 1832,,Gainesville,FL,32607",
    "payment": "Yinan Zhang,2313,1231,1231,1233,March,2023,111"
}
```
Err: 400
### Restaurant Login API
#### Target URL
```
serverURL: /api/loginRes"
```  
#### Fields
| Element Name  |        Description             | Type   |
| ------------- |:------------------------------:| ------:|
| id            | ID of the Restaurant           | String |
| hash          | Hashed password                | String |
| email         | Restaurant's email Address     | String |
| username      | Restaurant name                | String |
| address       | User's address information     | String |
| picture       | Picture of the restaurant      | String |
| type          | Type of the restaurant         | String |
| delivery_fee  | Delivery fee of the restaurant | Number |
| menu          | Menu of the restaurant         | Object |

#### Request
Method: `Post`

#### Response
Success: 200, return json with a Restaurant class and a token
```
{
    "_id": {
        "$oid": "5a1db7ec399490d5c64c7658"
    },
    "hash": "$2a$10$rw/iM6OcqjXFdOa45iC1Pugcz/xLa.bY2X.JzRVCzefkod.l/0/ZS",
    "email": "szechuanpalace@gatorbite.com",
    "username": "Szechuan Palace",
    "picture": "http://kreations.kaptainmyke.com/cp/cpimg/headers/szechuanpalace.png",
    "delivery_fee": 3,
    "type": "Chinese",
    "menu": [],
    "address": "2028 SW 34th St,,Gainesville,FL,32608"
    "__v": 2
}
```
Err: 400
## User CRUD API
### User Profile CRUD API
Get id from req.header for authentication and then crud user profile
#### Target URL
```
serverURL: /api/userUpdate
```
#### Fields
| Element Name  |        Description             | Type   |
| ------------- |:------------------------------:| ------:|
| address       | User's new address information | String |
| payment       | User's new payment information | String | 
#### Request
Method: `Post`
``` 
req.json{address, payment}    
req.header.authentication(token) 
```
#### Response
success: 200, return json with user class
```
User's old address and payment information:  
 
{
    "_id": {
        "$oid": "5a1ceddb48cb17cb6e25f63a"
    },
    "hash": "$2a$10$ntWyLaVnPcDvmLfKZ0DZee/vX38ZZm0IcvLU.yoRxhhpU.J4VeDte",
    "email": "usertest@gmail.com",
    "username": "angelo931018",
    "__v": 0,
    "address": "3527 SW  Apt 1832,,Gainesville,FL,32607",
    "payment": "Yinan Zhang,2313,1231,1231,1233,March,2023,111"
}  

User's new address and payment information:  

{
    "_id": {
        "$oid": "5a1ceddb48cb17cb6e25f63a"
    },
    "hash": "$2a$10$ntWyLaVnPcDvmLfKZ0DZee/vX38ZZm0IcvLU.yoRxhhpU.J4VeDte",
    "email": "usertest@gmail.com",
    "username": "angelo931018",
    "__v": 0,
    "address": "3700 SW  Apt 1632,,Gainesville,FL,32607",
    "payment": "Yinan Zhang,5678,7897,7788,1233,April,2020,666"
}
```
Err: 400
## Restaurant CRUD API
Get id from req.header.authentication and verify the token, then crud restaurant data
### Restaurant Profile CRUD API
Crud restaurant profile
#### Target URL
```
serverURL: /api/restUpdate
```
#### Fields
| Element Name  |        Description                         | Type   |
| ------------- |:------------------------------------------:| ------:|
| picture       | New picture of the  current restaurant     | String |
| type          | New type of the current restaurant         | String |
| delivery_fee  | New delivery_fee of the current restaurant | Number |
| address       | New address of the current restaurant      | String | 
#### Request
Method: `Post`
``` 
req.json{picture, type, dilivery_fee, address}  
req.header.authentication(token) 
```
#### Response
success: 200, return json with restaurant class
```
Restaurant's old picture, type, delivery fee and address information:  
 
{
    "_id": {
        "$oid": "5a1db7ec399490d5c64c7658"
    },
    "hash": "$2a$10$rw/iM6OcqjXFdOa45iC1Pugcz/xLa.bY2X.JzRVCzefkod.l/0/ZS",
    "email": "szechuanpalace@gatorbite.com",
    "username": "Szechuan Palace",
    "picture": "http://kreations.kaptainmyke.com/cp/cpimg/headers/szechuanpalace.png",
    "delivery_fee": 3,
    "type": "Chinese",
    "menu": [],
    "address": "2028 SW 34th St,,Gainesville,FL,32608"
    "__v": 2
} 

Restaurant's new picture, type, delivery fee and address information:  

{
    "_id": {
        "$oid": "5a1db7ec399490d5c64c7658"
    },
    "hash": "$2a$10$rw/iM6OcqjXFdOa45iC1Pugcz/xLa.bY2X.JzRVCzefkod.l/0/ZS",
    "email": "szechuanpalace@gatorbite.com",
    "username": "Szechuan Palace",
    "picture": "https://gumbyscolumbia.com/wp-content/uploads/2015/06/logo.png",
    "delivery_fee": 2,
    "type": "American",
    "menu": [],
    "address": "1057 NE 34th St,,Gainesville,FL,32648"
    "__v": 2
}
```
Err: 400
### Restaurant Menu CRUD API
Crud restaurant menu
#### Target URL
```
serverURL: /api/restMenuUpdate
```
#### Fields
| Element Name  |        Description                | Type   |
| ------------- |:---------------------------------:| ------:|
| name          | New dish name of this dish        | String |
| price         | New dish price of this dish       | String |
| dishId        | Dish Id of this dish              | Number |
| desc          | New dish description of this dish | String | 
#### Request
Method: `Post`
``` 
req.json{[{name, price, dishId, desc}]}  
req.header.authentication(token)   
```
#### Response
success: 200, return json with restaurant class
```
Restaurant's old menu:  
 
{
    "_id": {
        "$oid": "5a1db7ec399490d5c64c7658"
    },
    "hash": "$2a$10$rw/iM6OcqjXFdOa45iC1Pugcz/xLa.bY2X.JzRVCzefkod.l/0/ZS",
    "email": "szechuanpalace@gatorbite.com",
    "username": "Szechuan Palace",
    "picture": "http://kreations.kaptainmyke.com/cp/cpimg/headers/szechuanpalace.png",
    "delivery_fee": 3,
    "type": "Chinese",
    "menu": [],
    "address": "2028 SW 34th St,,Gainesville,FL,32608"
    "__v": 2
} 

Restaurant's new menu:  

{
    "_id": {
        "$oid": "5a1db7ec399490d5c64c7658"
    },
    "hash": "$2a$10$rw/iM6OcqjXFdOa45iC1Pugcz/xLa.bY2X.JzRVCzefkod.l/0/ZS",
    "email": "szechuanpalace@gatorbite.com",
    "username": "Szechuan Palace",
    "picture": "http://kreations.kaptainmyke.com/cp/cpimg/headers/szechuanpalace.png",
    "delivery_fee": 3,
    "type": "Chinese",
    "menu": [
        {
            "desc": "",
            "price": 4.5,
            "name": "Fried Dumplings",
            "dishId": 1
        },
        {
            "desc": "",
            "price": 9.95,
            "name": "Sweet and Sour Chicken",
            "dishId": 2
        },
        {
            "dishId": 3,
            "name": "Spring Roll",
            "price": 2.1,
            "desc": ""
        },
        {
            "dishId": 4,
            "name": "Chinese Donut",
            "price": 3,
            "desc": ""
        },
        {
            "desc": "",
            "price": 8.95,
            "name": "Szechuan Tofu",
            "dishId": 5
        },
        {
            "dishId": 6,
            "name": "Kung Pao Eggplant",
            "price": 9.25,
            "desc": ""
        },
        {
            "desc": "",
            "price": 11.75,
            "name": "Tangerine Chicken",
            "dishId": 7
        },
        {
            "dishId": 8,
            "name": "Peking Duck",
            "price": 22.75,
            "desc": ""
        },
        {
            "dishId": 9,
            "name": "Curry Chicken Dinner",
            "price": 9.75,
            "desc": ""
        }
    ],
    "address": "2028 SW 34th St,,Gainesville,FL,32608"
    "__v": 2
}
```  
Err:400  
## Order API
### Get All Restaurants API
Get all the restaurants information 
#### Target URL
```
serverURL: /api/restaurant
```
#### Request
Method: `Get`
#### Response
Success: 200, return [restaurant]  
Err: 400  
### Get Single Restaurant API
Get a certain restaurant information  
#### Target URL
```
serverURL: /api/dished/:id
```
#### Request
Method: `Get`
#### Response
Success: 200, return restaurant class
```
{
    "_id": {
        "$oid": "5a1dbc2de2c0bc02bf77234f"
    },
    "hash": "$2a$10$hqCSjr0JoIZDKXxpf7w9GuzXY9GQnQJJyZpACfmjilT09qEktyK7y",
    "email": "CourtOfHeros@gatorbite.com",
    "username": "Court of Hero's",
    "__v": 0,
    "picture": "https://eatstreet-static.s3.amazonaws.com/assets/images/restaurant_logos/court-of-heros-8364_1417463900412.png",
    "delivery_fee": 4,
    "type": "American",
    "menu": [
        {
            "dishId": 1,
            "name": "Chicken Basket",
            "price": 10,
            "desc": ""
        },
        {
            "dishId": 2,
            "name": "Garlic Rolls",
            "price": 8,
            "desc": ""
        },
        {
            "desc": "",
            "price": 9,
            "name": "Chesse Fries",
            "dishId": 3
        },
        {
            "desc": "",
            "price": 9,
            "name": "Corn Dogs",
            "dishId": 4
        },
        {
            "dishId": 5,
            "name": "Balls of Fire",
            "price": 14,
            "desc": ""
        },
        {
            "desc": "",
            "price": 13,
            "name": "Quesadilla",
            "dishId": 6
        },
        {
            "dishId": 7,
            "name": "Onion Rings",
            "price": 7,
            "desc": ""
        },
        {
            "desc": "",
            "price": 16,
            "name": "Pepperoni Rolls",
            "dishId": 8
        },
        {
            "desc": "",
            "price": 10,
            "name": "Garden Salad",
            "dishId": 9
        }
    ],
    "address": "2030 SW 34th St,,Gainesville,FL,32607"
}
```
Err: 400
### Order Submit API
User submits an order to the server 
#### Target URL
```
serverURL: /api/submitOrder
```  
#### Fields
| Element Name   |        Description             | Type   |
| -------------- |:------------------------------:| ------:|
| id             | ID of the order                | String |
| price          | Price of the order             | Number |
| restaurantName | Restaurant name of this order  | String |
| restaurantId   | Restaurant ID of this order    | String |
| address        | User's address for this order  | String |
| username       | User's name for this order     | String |
| orderDate      | The date of this order         | String |
| order          | The detail of this order       | Object |

#### Request
Method: `Post`
```
req.header.authentication(token)    
req.json{_id, username, restaurantName, restaurantId, order, address, price, orderDate}
```
#### Response
Success: 200, return [order] with respect to this user
```
{
    "_id": {
        "$oid": "5a1dd37ab8c81dd7f59c7da8"
    },
    "price": 44,
    "address": "3527 SW 20th Avenue Apt 1832,undefined,Gainesville,FL,32607",
    "restaurantName": "Gumby's Pizza",
    "restaurantId": "5a1db924e2c0bc02bf77234e",
    "username": "angelo931018",
    "userId": "5a1ceddb48cb17cb6e25f63a",
    "orderDate": {
        "$date": "2017-11-28T21:22:02.610Z"
    },
    "order": [
        {
            "name": "Aloha Chicken Pizza",
            "number": 1,
            "_id": {
                "$oid": "5a1dd37ab8c81dd7f59c7dab"
            }
        },
        {
            "name": "BBQ Bash Pizza",
            "number": 1,
            "_id": {
                "$oid": "5a1dd37ab8c81dd7f59c7daa"
            }
        },
        {
            "name": "Bacon Chesseburg Pizza",
            "number": 1,
            "_id": {
                "$oid": "5a1dd37ab8c81dd7f59c7da9"
            }
        }
    ],
    "__v": 0
}
```
Err: 400
### Restaurant Get All Orders API
A restaurant get all the orders
#### Target URL
```
serverURL: /api/getOrder
```
#### Request
Method: `Get`
```
req.header.authentication(token) 
```
#### Response
Success: 200, return [order] with respect to this restaurant  
Err: 400
### User Get All Orders API
A user get all the orders
#### Target URL
```
serverURL: /api/getUserOrder
```
#### Request
Method: `Get`
```
req.header.authentication(token) 
```
#### Response
Success: 200, return [order] with respect to this user  
Err: 400    