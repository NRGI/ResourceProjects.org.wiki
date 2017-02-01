It gives the data of country.

**Resource URI**

`/countries/{id}`

**Resource Properties**

|Property|Description   |
|---|---|
|id |A string that uniquely identifies the country. |

**Response Attribute**

```
{
    errorList: Array,
    commodities:{
        _id: String,
        commodity_id: String,
        commodity_name: String,
        commodity_type: String
    }, 
    country: {
        _id: String,
        iso2: String,
        name: String,
        country_aliases: Array,
        country_commodity: Array
    }
}   
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/countries/GH

Response

HTTP Status Code 200

```
{
    errorList: [],
    commodities:{
        _id: "5808851f5e0ba42fc79bd480",
        commodity_id: "manganese",
        commodity_name: "Manganese",
        commodity_type: "mining"
    }, 
    country: {
        _id: "5808851f5e0ba42fc79bd565",
        iso2: "GH",
        name: "Ghana",
        country_aliases: [],
        country_commodity: []
    }
} 
```







