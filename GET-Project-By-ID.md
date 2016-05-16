It gives the data of project like project title, aliases, country, commodities and so on.

**Resource URI**

`/projects/{id}`

**Resource Properties**

|Property|Description   |
|---|---|
|id |A string that uniquely identifies the project. |

**Response Attribute**

```
{
    _id: String,
    proj_id: String
    proj_name: String,
    proj_established_source:
        {
            _id: String,
            source_name: String,
            source_type: String,
            source_type_id":
                {
                    _id: String,
                    source_type_name: String,
                    source_type_id: String,
                    source_type_authority: String,
                    source_type_examples: String,
                    source_type_url_type: String,
                    source_type_display: Boolean (true or false)
                },
            source_url: String,
            source_archive_url: String,
            source_notes: String,
            staged: Boolean (true or false),
            possible_duplicate: Boolean (true or false),
            create_date: Date,
            create_author: Array,
            retrieve_date: Date,
            source_date: Date
        },
    description: String,
    _keywords: Array,
    proj_status: [
        {
            source: String, 
            _id: String,
            timestamp: Date,
            string: String
        }
    ],
    proj_company_share: Array,
    proj_operated_by: Array,
    proj_coordinates: [
        {   
            source: String,
            loc: Array, 
            _id: String,
            timestamp: Date
        }
    ],
    proj_address: Array,
    proj_commodity: [
        {
            source: String,
            commodity:
                {
                    commodity_name: String,
                    commodity_type: String,
                    commodity_id: String,
                    _id: String,
                    commodity_aliases: Array
                },
            _id: String,
            timestamp: Date 
        }
    ],
    proj_country:[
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
    proj_aliases:[
        {
            _id: String,
            alias: String
        }
    ],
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
    source_type:[
        {
            p: Boolean (true or false),
            c: Boolean (true or false)
        }
    ],
    coordinates: [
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


`curl -GET http://end-point-uri/projects/`

Response

HTTP Status Code 200

```
```
