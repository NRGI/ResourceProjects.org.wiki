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
    description: String,
    oo_concession_id: String,
    oo_url_api: String,
    oo_url_wiki: String,
    oo_source_date: String,
    oo_details: Object,
    concession_polygon: [
        {
            loc: Array,
            _id: String,
            timestamp: Date
        }
    ],
    concession_commodity: [
        {
            _id: String,
            commodity_name: String,
            commodity_type: String,
            commodity_id: String
        }
    ],
    concession_type: [
        {
            source: String,
            string: String,
            _id: String,
            timestamp: Date
        }
    ],
    concession_status: [
        {
            source: String,
            _id: String,
            timestamp: Date,
            string: String
        }
    ],
    concession_company_share: Array,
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
    concession_aliases: [
        {
            _id: String,
            alias: String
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
    description: "<p>yes</p><p>no</p>",
    oo_concession_id: "junkid",
    oo_url_api: "http://api.openoil.net/concession/BR/ES-M-525",
    oo_url_wiki: "http://repository.openoil.net/wiki/Brazil",
    oo_source_date: "2016-03-28T06:04:50.385Z",
    oo_details: 
        {
            "Vencimento1º": "20.01.2012",
            "Operador": "Petrobras",
            "Observacao": "",
            "Contrato": "BM-ES-23",
            "Concessionários": "*Petrobras - 65%, Inpex - 15%, PTTEP Brasil - 20%"
        },
    concession_polygon: [
        {
            loc: [
                11.748649323579226,
                -17.210253839242714
            ],
            _id: "56f8c98288a7024614708fd5",
            timestamp: "2016-03-28T06:04:49.711Z"
        },
        ...
    ],
    concession_commodity: [
        {
            _id: "56f8c98288a702461470903c",
            commodity_name: "Ferrochrome",
            commodity_type: "mining",
            commodity_id: "ferrochrome"
        },
        ...
    ],
    concession_type: [
        {
            source: "56747e060e8cc07115200ee6",
            string: "offshore",
            _id: "56f8c98288a7024614708fd8",
            timestamp: "2016-03-28T06:04:49.711Z"
        },
        ...
    ],
    concession_status: [
        {
            source: "56747e060e8cc07115200ee6",
            _id: "56f8c98288a7024614708fd9",
            timestamp: "2016-03-28T06:04:49.727Z",
            string: "exploration"
        }
    ],
    concession_company_share: [ ],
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
    concession_aliases: [
        {
            _id: "56a7d75bd9caddb614ab02b3",
            alias: "Block aye"
        },
        ...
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
