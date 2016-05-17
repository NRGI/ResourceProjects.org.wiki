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
    _id: String,
    iso2: String,
    name: String,
    country_aliases: Array
}   
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/countries/ML`

Response

HTTP Status Code 200

```
{
    _id: "56fcd1e4be65cd01000bd36d",
    iso2: "ML",
    name: "Mali",
    country_aliases: [ ]
} 
```







