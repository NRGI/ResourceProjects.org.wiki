**Resource URI**

`login`

**Resource URI**

`users/{id}`

**Response Attribute**

```
{   
    success: Boolean (true or false),
    user: 
        {
            _id: String,
            first_name: String,
            last_name: String,
            username: String,
            email: String,
            salt: String,
            created_by: String,    
            creation_date: String,  
            role: Array
        }    
}
```

**HTTP POST**

**Request Payload**

```
{
    password: "password",
    username: "user"
}
```

*Default Request*

`curl -X "POST" http://end-point-uri/login`

Request

HTTP Status Code 200

```
{   
    success: true,
    user: 
        {
            _id: "569976c21dad48f614cc8125",
            first_name: "User",
            last_name: "User",
            username: "user",
            email: "user@resourcegovernance.org",
            salt: "NN517SW7g4qEJv7yPtmqvGy3cA1UYCljJTXUI6qxG0E7yvS4XZwmEGe7m2MroaVXIbMSuXo6vZGUyh5kEiG",
            created_by: "569976c21dad48f614cc8125",    
            creation_date: "2016-03-28T06:04:50.668Z",  
            role: [
                "admin"
            ]
        }    
}
```
