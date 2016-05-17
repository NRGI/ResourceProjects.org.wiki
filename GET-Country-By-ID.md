It gives the data of country.

**Resource URI**

`/countrycommodity/{id}`

**Resource Properties**

|Property|Description   |
|---|---|
|id |A string that uniquely identifies the company group. |

**Response Attribute**

```
{
    commodities: [
        {
            _id: String,
            commodity_name: String,
            commodity_type: String,
            commodity_id: String,
        }
    ]
}   
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/countrycommodity/56fcd1e3be65cd01000bd278`

Response

HTTP Status Code 200

```
{
    commodities: [
        {
            _id: "56fcd1e3be65cd01000bd278",
            commodity_name: "Gold",
            commodity_type: "mining",
            commodity_id: "gold",
        },
        ...
    ]
}     
```










