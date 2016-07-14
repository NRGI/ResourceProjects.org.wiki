Getting Payments.

**Resource URI**

`payments`

**Response Attributes**

```
{ 
    data: [
        { 
            name: String,
            children: [
                { 
                    name: String,
                    children: Array,
                    size: Integer
                },
                ...
            ]
        }
    ],
    transfers: Array
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/payments`

Response

HTTP Status Code 200

```
{ 
    data: [
        { 
            name: "payments",
            children: [
                { 
                    name: "Guam",
                    children: [],
                    size: 1
                },
                { 
                    name: "Bermuda",
                    children: [
                        {
                            name: "Jubilee Field",
                            size: 1
                        },
                        { 
                            name: "Lagamar",
                            size: 1
                        },
                        { 
                            name: "LAST",
                            size: 1
                        }
                    ],
                    size: 3
                },
                ...
            ]
        }
    ],
    transfers: []
}
```