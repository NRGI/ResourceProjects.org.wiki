**Resource URI**

`/projects/`

**Response Attribute**

```
{   
    count: Integer,
    data: [
        {
            _id: String,
            proj_id: String,
            proj_name: String,
            proj_coordinates: [
                { 
                    source: String,
                    loc: Array,
                    _id: String,
                    timestamp: Date
                }
            ],
            coordinates: [
                { 
                    lat: Number,
                    lng: Number,
                    message: String,
                    timestamp: Date,
                    type: String,
                    id: String,
                }
            ]
        }
    ]
}   
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/projects/`

Response

HTTP Status Code 200

```
{   
    count: 54,
    data: [
        {
            _id: "56a930f41b5482a31231ef43",
            proj_id: "ad-agne-11geq3",
            proj_name: "Agnes",
            proj_coordinates: [
                { 
                    source: "56747e060e8cc07115200ee6",
                    loc: [
                        79.22885591,
                        -44.84381911
                    ],
                    _id: "56f8c98288a70246147090de",
                    timestamp: "2016-03-28T06:04:49.711Z"
                }
            ],
            coordinates: [
                { 
                    lat: 79.22885591,
                    lng: -44.84381911,
                    message: "<a href='project/ad-agne-11geq3'>Agnes</a></br>Agnes",
                    timestamp: "2016-03-28T06:04:49.711Z",
                    type: "project",
                    id: "ad-agne-11geq3",
                }
            ]
        },
        ...
    ]
}  
```
