# Table of Contents
- [Login](#login)

# API Documentation
<details>
  <summary>Login</summary>

### Target URL

`"localhost:3000" + "/login"`

### Request

Method: `POST`

Example

```json
{
   "username" : "myUserName",
   "password" : "myPASSW1234!"
}
```

Fields

| Elements | Descriptions                   | Type | Required |
| -------- | ------------------------------ |------| -------- |
| username | The username cannot be empty  |String|  true    |
| password | The password cannot be empty   |String|  true    |

### Response

{
    "result": "login success"
}
Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
</details>

<details>
  <summary>Register</summary>

### Target URL

`"localhost:3000" + "/register"`

### Request

Method: `POST`

Example

```json
{
   "username" : "myUserName",
   "password" : "myPASSW1234!"
}
```

Fields

| Elements | Descriptions                   | Type | Required |
| -------- | ------------------------------ |------| -------- |
| username | The username cannot be empty  |String|  true    |
| password | The password cannot be empty   |String|  true    |

### Response

{
    "result": "registration success"
}
Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
</details>

<details>
  <summary>Create Post</summary>

### Target URL

`"localhost:3000" + "/create"`

### Request

Method: `POST`

Example

```json
{
    "name":"Laptop Stand",
    "description": "Useful to put laptop in a height and at a distance.",
    "location": "4000 SW 34th St Block #733C",
    "dimensions": "5 x 2 x 6 m",
    "weight":10,
    "age": 1,
    "count": 2
}
```

Fields

| Elements 	| Descriptions                   | Type | Required |
| -------------	| ------------------------------ |------| -------- |
| name	   	| Name of the product		 |String|  true    |
| description	| Description of the item 	 |String|  true    |
| location	| Location to pickup the item    |String|  true    |
| dimensions	| Dimensions of the item         |String|  true    |
| weight	| Weight of the item             |int	|  true    |
| age		| Age of the item	         |int	|  true    |
| count		| No pof items		         |int	|  true    |


### Response

{
    "result": "post creation success"
}
Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
</details>

<details>
  <summary>Edit post</summary>

### Target URL

`"localhost:3000" + "/update/<post_id>"`

### Request

Method: `PATCH`

Example

```json
{
    "name":"Steel Laptop Stand",
    "weight": 11,
    "count": 1
}
```

Fields

Same as create post fields.
Eg: 
{
    "name":"Steel Laptop Stand",
    "weight": 11,
    "count": 1
}

### Response

<Upadated post details>
{
    "ID": 5,
    "CreatedAt": "2022-02-04T20:42:18.1731823-05:00",
    "UpdatedAt": "2022-02-04T20:47:02.5941861-05:00",
    "DeletedAt": null,
    "name": "Steel Laptop Stand",
    "description": "Useful to put laptop in a height and at a distance.",
    "location": "4000 SW 34th St Block #733C",
    "dimensions": "5 x 2 x 6 m",
    "weight": 11,
    "age": 1,
    "count": 1
}
Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
</details>
<details>
  <summary>Delete post</summary>

### Target URL

`"localhost:3000" + "/delete/<post_id>"`

### Request

Method: `DELETE`

Example

localhost:8080/delete/5

### Response

<Deleted post details>
{
    "ID": 5,
    "CreatedAt": "2022-02-04T20:42:18.1731823-05:00",
    "UpdatedAt": "2022-02-04T20:47:02.5941861-05:00",
    "DeletedAt": null,
    "name": "Steel Laptop Stand",
    "description": "Useful to put laptop in a height and at a distance.",
    "location": "4000 SW 34th St Block #733C",
    "dimensions": "5 x 2 x 6 m",
    "weight": 11,
    "age": 1,
    "count": 1
}
Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
</details>



<details>
  <summary>Get posts</summary>

### Target URL

`"localhost:3000" + "/read"`

### Request

Method: `GET`

Example

localhost:8080/read


### Response

<All post details>

Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
</details>
<details>
  <summary>Place Order</summary>

### Status Codes
  
  - While placing orders initially we keep it in pending state and then we move it to confirmed state.
  - Once we delete we move status as cancelled state
  ``` 
	PENDING               status = 0
	CONFIRMED             status = 1
	CANCELLED             status = 2

```
  
### Target URL

`"localhost:8080" + "/placeOrder"`

### Request

Method: `POST`

Example

 ### Request
  `localhost:8080/placeOrder`
  
  `Body :{
    "posts":[
        {
            "count": 1,
            "productId": 2
        },
         {
            "count": 2,
            "productId": 3
        }
    ]
}`
  
### Response

 ```json
 {
    "orderId": 8,
    "result": "order successfully placed!"
}
```

Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
 
#### GIF
![placeOrder](https://user-images.githubusercontent.com/22216660/161361061-93ce1cb2-5fe8-4563-a9a9-005445585be7.gif)


</details>
<details>
  <summary>View All Orders Of All Users</summary>
  

### Target URL

`"localhost:8080" + "/allorders"`

### Request

Method: `GET`

Example

 ### Request
  `localhost:8080/allOrders`
 
  
-  This API is for sellers to view all the orders.
  
  
### Response

 ```json
{
    "Page": 1,
    "TotalPages": 1,
    "Orders": [
        {
            "ID": 1,
            "CreatedAt": "2022-04-01T17:22:12.7615198-04:00",
            "UpdatedAt": "2022-04-01T17:22:12.7615198-04:00",
            "DeletedAt": null,
            "posts": [],
            "Status": 1
        },
        {
            "ID": 2,
            "CreatedAt": "2022-04-01T17:29:50.5213792-04:00",
            "UpdatedAt": "2022-04-01T17:29:50.5213792-04:00",
            "DeletedAt": null,
            "posts": [
                {
                    "count": 1,
                    "productId": 1
                }
            ],
            "Status": 1
        },
        {
            "ID": 3,
            "CreatedAt": "2022-04-01T17:35:38.8661683-04:00",
            "UpdatedAt": "2022-04-01T17:35:38.8661683-04:00",
            "DeletedAt": null,
            "posts": [
                {
                    "count": 1,
                    "productId": 1
                }
            ],
            "Status": 1
        },
       
    ]
}
```

Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
 
#### GIF
![GetAllOrders](https://user-images.githubusercontent.com/22216660/161361088-d3c39376-73de-4478-8374-0e7edb24228b.gif)


</details>
<details>
  <summary>View Particular Order</summary>

### Target URL

`"localhost:8080" + "/order/:orderId"`

### Request

Method: `GET`

Example

 ### Request
  `localhost:8080/order/5`
 
### Response

 ```json
{
    "ID": 5,
    "CreatedAt": "2022-04-01T17:41:37.7922598-04:00",
    "UpdatedAt": "2022-04-01T17:41:37.7922598-04:00",
    "DeletedAt": null,
    "posts": [
        {
            "count": 1,
            "productId": 1
        }
    ],
    "Status": 1
}
```

Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
 
#### GIF
![GetOrderByOrderId](https://user-images.githubusercontent.com/22216660/161361113-5775d004-92b1-469c-aa9c-b953e1cfc2bd.gif)


</details>
<details>
  <summary>Cancel Order</summary>

### Target URL

`"localhost:8080" + "/cancelOrder/:OrderId"`

  
  It take the user id from the session.
### Request

Method: `GET`

Example

 ### Request
  `localhost:8080/cancelOrder/3`
 
### Response

 ```json
{
    "ID": 3,
    "CreatedAt": "2022-04-01T17:35:38.8661683-04:00",
    "UpdatedAt": "2022-04-01T21:08:07.3701319-04:00",
    "DeletedAt": null,
    "posts": [
        {
            "count": 1,
            "productId": 1
        }
    ],
    "Status": 2
}
```
- Status is updated to 2 - Which means order is cancelled.
Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
 
#### GIF
![CancelOrder](https://user-images.githubusercontent.com/22216660/161361146-f68eb327-540d-44b1-aeb8-8c8176b5a4f3.gif)



</details>
<details>
  <summary>View all Order of the particular user</summary>

### Target URL

`"localhost:8080" + "/orders"`

  
  It takes the user id from the session.
### Request

Method: `GET`

Example

 ### Request
  `localhost:8080/orders`
 
### Response

 ```json
{
    "ID": 3,
    "CreatedAt": "2022-04-01T17:41:37.7922598-04:00",
    "UpdatedAt": "2022-04-01T17:41:37.7922598-04:00",
    "DeletedAt": null,
    "posts": [
        {
            "count": 1,
            "productId": 1
        }
    ],
    "Status": 1
}
```

Possible status: 200, 400, 401

Message format: json

Example

`Code: 200 OK`
	
#### GIF
![GetOrdersByUser](https://user-images.githubusercontent.com/22216660/161361160-af859ae2-e114-4ad4-ad9e-b63bcd14fca2.gif)

</details>
