It gives the data of concession like concession title, aliases, country, commodities and so on.

**Resource URI**

`/concessions/{id}`

**Resource Properties**

|Property|Description   |
|---|---|
|id |A string that uniquely identifies the concession. |

**Response Attribute**

```
{
    _id: String,
    concession_name: String,
    concession_established_source: String,
    concession_commodity: [
        {
            _id: String,
            commodity_name: String,
            commodity_type: String,
            commodity_id: String
        }
    ],
    concession_operated_by: Array,
    concession_country: [
        {
            source: String,
            country: 
                { 
                    iso2: String,
                    name: String,
                    _id: String,
                    country_aliases: Array
                },
            _id: String,
            timestamp: Date   
        }
    ],
    contracts: [
        {
            _id: String,
            contract_id: String
        }
    ],
    source_type: 
        {
            p: Boolean (true or false),
            c: Boolean (true or false)
        },
    polygon: [
        coordinate: [
            {
                lat: Number,
                lng: Number,
            }
        ]
    ],
    proj_coordinates: [
        {
            lat: Number,
            lng: Number,
            message: String,
            timestamp: Date,
            type: String,
            id: String
        }
    ]
}   
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/concessions/56fcd3bcbe65cd01000bd563`

Response

HTTP Status Code 200

```
{
    _id: "56fcd3bcbe65cd01000bd563",
    concession_name: "Block 0 A",
    concession_established_source: "56fcd3b9be65cd01000bd3ea",
    concession_commodity: [
        {
            _id: "56f8c98288a702461470903c",
            commodity_name: "Ferrochrome",
            commodity_type: "mining",
            commodity_id: "ferrochrome"
        },
        ...
    ],
    concession_operated_by: [ ],
    concession_country: [
        {
            source: "56747e060e8cc07115200ee6",
            country: 
                { 
                    iso2: "AD",
                    name: "Andorra",
                    _id: "56f8c98288a7024614708e98",
                    country_aliases: [ ]
                },
            _id: "56f8c98288a7024614708fda",
            timestamp: "2016-03-28T06:04:49.711Z"   
        }
    ],
    contracts: [
        {
            _id: "56a2eb4345d114c30439ec22",
            contract_id: "ocds-591adf-PH9670211788RC"
        },
        ...
    ],
    source_type: 
        {
            p: true,
            c: false
        },
    polygon: [
        coordinate: [
            {
                lat: 11.748649323579226,
                lng: -17.210253839242714
            },
            ...
        ]
    ],
    proj_coordinates: [
        {
            lat: 79.22885591,
            lng: -44.84381911,
            message: "Agnes",
            timestamp: "2016-03-28T06:04:49.711Z",
            type: "project",
            id: "ad-agne-11geq3"
        },
        ...
    ]
}   
```
