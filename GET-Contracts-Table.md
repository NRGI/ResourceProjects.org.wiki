**Resource URI**

`/contract_table/{type}/{id}`

**Resource Properties**

|Property|Description   |
|---|---|
|id | |
|type | |

**Response Attribute**

```
{
    contracts: [
        {
            _id: String,
            id: String,
            contract_name: String,
            contract_country: 
                {
                    code: String,
                    name:String
                },
            contract_commodity: Array,     
            companies: 0
        }
    ]
}    
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/contract_table/country/57100133bd08c40100abf6de`

Response

HTTP Status Code 200

```
{
    contracts: [
        {
            _id: "ocds-591adf-IQ2189765450RC",
            id: "",
            contract_name: "Iraqi Kurdistan, Sterling- Sangaw North Block, Production Sharing Agreement, 2007",
            contract_country: 
                {
                    code: "IQ",
                    name: [ ]
                },
            contract_commodity: [
                "Hydrocarbons"
            ],     
            companies: 0
        }
    ]
}    
```
