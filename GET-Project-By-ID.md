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


`curl -GET http://end-point-uri/projects/no-alvh-qlnuxr`

Response

HTTP Status Code 200

```
{
    _id: "56fcd58f641ff90100864fb1",
    proj_id: "no-alvh-qlnuxr",
    proj_name: "Alvheim",
    proj_established_source:
        {
            _id: "56747e060e8cc07115200ee6",
            source_name: "source 3",
            source_type: "source id 3",
            source_type_id":
                {
                    _id: "56e8736944442a3824141429",
                    source_type_name: "UK Mandatory payment disclosure",
                    source_type_id: "ukdis",
                    source_type_authority: "disclosure",
                    source_type_examples: "Mandatory company disclosure 
                        (eg. http://www.detnor.no/wp-content/uploads/2015/03/DETNOR-Annual-Report-2014.pdf?d5b1f2 )",
                    source_type_url_type: "Direct link to data in PDF report",
                    source_type_display: true
                },
            source_url: "google.com",
            source_archive_url: "sheets.google.com",
            source_notes: "notes notes notes notes notes 
                notes notes notes notes notes notes 
                notes notes notes",
            staged: true,
            possible_duplicate: false,
            create_date: "2016-05-12T07:39:08.723Z",
            create_author: [
                "569976c21dad48f614cc8126"
            ],
            retrieve_date: "2016-05-12T07:39:08.723Z",
            source_date: "2016-05-12T07:39:08.723Z"
        },
    description: "<p>yes</p><p>no</p>",
    _keywords: [
        "agn"
    ],
    proj_status: [
        {
            source: "56747e060e8cc07115200ee6", 
            _id: "56f8c98288a70246147090dd",
            timestamp: "2016-03-28T06:04:49.828Z",
            string: "development"
        }
    ],
    proj_company_share: [ ],
    proj_operated_by: [ ],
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
    proj_address: [ ],
    proj_commodity: [
        {
            source: "56747e060e8cc07115200ee3",
            commodity:
                {
                    commodity_name: "Ferrotitanium",
                    commodity_type: "mining",
                    commodity_id: "ferrotitanium",
                    _id: "56f8c98288a702461470900f",
                    commodity_aliases: [ ]
                },
            _id: "56f8c98288a70246147090e1",
            timestamp: "2016-03-28T06:04:49.711Z" 
        }, 
        ...
    ],
    proj_country:[
        {
            source: "56747e060e8cc07115200ee3",
            country:
                {
                    iso2: "AD",
                    name: "Andorra",
                    _id: "56f8c98288a7024614708e98",
                    country_aliases: [ ]
                },
            _id: "56f8c98288a70246147090e2",
            timestamp: "2016-03-28T06:04:49.711Z"
        }
    ],
    proj_aliases:[
        {
            _id: "56a939e649434cfc1354d64d",
            alias: "project bbb"
        }
    ],
    concessions:[
        {
            _id: "56a2b8236e585b7316655794",
            concession_name: "Block A"
        },
        ...
    ],
    contracts:[
        {
            _id: "56a2eb4345d114c30439ec20",
            contract_id: "ocds-591adf-YE2702919895RC"
        }
    ],
    source_type:[
        {
            p: true,
            c: false
        }
    ],
    coordinates: [
        {
            lat: 79.22885591,
            lng: -44.84381911,
            message: "Agnes",
            timestamp: "2016-03-28T06:04:49.711Z",
            type: "project",
            id: "ad-agne-11geq3"
        }
    ]
}   
```
