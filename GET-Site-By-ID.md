It gives the data of site or field like title, country, commodities and so on.

**Resource URI**

`/sites/{id}`

**Resource Properties**

|Property|Description   |
|---|---|
|id |A string that uniquely identifies the site or field. |

**Response Attribute**

```
{
    _id: String,
    site_name: String,
    site_established_source: String,
    description: String,
    _keywords: Array,
    site_status: 
        {
            source: String,
            _id: String, 
            timestamp: Date,
            string: String
        },    
    site_company_share: Array,
    site_operated_by: Array,
    site_commodity:[ 
        {
            _id: String,
            commodity_name: String,
            commodity_type: String, 
            commodity_id: Date 
        }    
    ],
    site_coordinates:[ 
        {
            source: String,
            loc: Array,
            _id: String, 
            timestamp: Date 
        }    
    ],
    site_country:[ 
        {
            source: String, 
            country: 
                {
                    iso2: String,
                    name: String,
                    _id: String
                },
           _id: String,
           timestamp: Date 
       }    
    ],
    site_address:[ 
        {
            source: String, 
            string: String,
           _id: String,
           timestamp: Date 
       }    
    ],
    site_aliases:[ 
        {
           _id: String,
           alias: String 
       }    
    ],
    field: Boolean (true or false),
    concessions:[ 
        {
           _id: String,
           concession_name: String 
       }    
    ],
    contracts:[ 
        {
           _id: String,
           contract_id: String 
       }    
    ],
    projects:[ 
        {
           _id: String,
           proj_id: String,
           proj_name: String 
       }    
    ],
    coordinates:[ 
        {
            lat: Number,
            lng: Number,
            message: String,
            timestamp: Date,
            type: String,
            id: String
        }  
    ],
    source_type: 
        {
            p: Boolean (true or false),
            c: Boolean (true or false)
        }
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/sites/56fcd3d9be65cd01000bd886`

Response

HTTP Status Code 200

```
{
    _id: "56fcd3d9be65cd01000bd886",
    site_name: "Nsuta",
    site_established_source: "56fcd3d8be65cd01000bd79c",
    description: String,
    _keywords: [
        "nsuta"
    ],
    site_status: 
        {
            source: "56fcd3d8be65cd01000bd79c",
            _id: "56fcd3d9be65cd01000bd887", 
            timestamp: "2015-01-01T00:00:00.000Z",
            string: "production"
        },    
    site_company_share: [ ],
    site_operated_by: [ ],
    site_commodity:[ 
        {
            _id: "56fcd1e3be65cd01000bd249",
            commodity_name: "Manganese",
            commodity_type: "mining", 
            commodity_id: "manganese" 
        },
        ...    
    ],
    site_coordinates:[ 
        {
            source: "56fcd3d8be65cd01000bd79c",
            loc: [
                5.273368,
                -1.98213
            ],
            _id: "56fcd3d9be65cd01000bd889", 
            timestamp: "2016-03-31T07:29:38.779Z" 
        }    
    ],
    site_country:[ 
        {
            source: "56fcd3d8be65cd01000bd79c", 
            country: 
                {
                    iso2: "GH",
                    name: "Ghana",
                    _id: "56fcd1e4be65cd01000bd32e"
                },
           _id: "56fcd3d9be65cd01000bd88b",
           timestamp: "2016-03-31T07:29:38.779Z" 
       }    
    ],
    site_address:[ 
        {
            source: "56fcd3d8be65cd01000bd79c", 
            string: "Nsuta",
           _id: "56fcd3d9be65cd01000bd88a",
           timestamp: "2016-03-31T07:29:38.779Z" 
       }    
    ],
    site_aliases:[ ],
    field: false,
    concessions:[ ],
    contracts:[ ],
    projects:[ 
        {
           _id: "56fcd3d9be65cd01000bd882",
           proj_id: "gh-nsut-ezd3pp",
           proj_name: "Nsuta mIne" 
       }    
    ],
    coordinates:[ 
        {
            lat: 5.273368,
            lng: -1.98213,
            message: "Nsuta",
            timestamp: "2016-03-31T07:29:38.779Z",
            type: "site",
            id: "56fcd3d9be65cd01000bd886"
        }  
    ],
    source_type: 
        {
            p: false,
            c: true
        }
}
```
