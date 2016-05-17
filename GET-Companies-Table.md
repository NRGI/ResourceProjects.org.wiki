**Resource URI**

`/company_table/{type}/{id}`

**Resource Properties**

|Property|Description   |
|---|---|
|id |A string that uniquely identifies the company group. |
|type | |

**Response Attribute**

```
{
    companies: [
        {
            _id: String,
            company_name: String,
            company_groups: [
                {
                    _id: String,
                    company_group_name: String
                }
            ]
        }
    ],    
    query: Array
}   
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/company_table/project/57100216bd08c40100ac0751`

Response

HTTP Status Code 200

```
{
    companies: [
        {
            _id: "57100215bd08c40100ac06a6",
            company_name: "Rio Tinto",
            company_groups: [
                {
                    _id: "571001e7bd08c40100abff2c",
                    company_group_name: "Rio Tinto"
                }
            ]
        },
        ...
    ],    
    query: [ ]
}   
```










