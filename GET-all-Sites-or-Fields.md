
**Resource URI**

`sites/{limit}/{skip}/{field}`

**Resource Properties**

|Parameter|Description   |
|---|---|
|limit|It limit the search. Default is 50. Eg. sites/50/0|
|skip|Offset of next page result. Default is 0. Eg. sites/50/0|
|field||

**Resource Properties**

|Parameter|Description   |
|---|---|
|limit|It limit the search. Default is 50. Eg. commodities/50/0|
|skip|Offset of next page result. Default is 0. Eg. commodities/50/0|

**Response Attribute**

```
{
   count: Integer,
   data: [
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
         site_commodity: 
             {
                 _id: String,
                 commodity_name: String,
                 commodity_type: String,
                 commodity_id: String,
             },
         site_coordinates: 
             {
                 source: String,
                 loc: Array,
                 _id: String,
                 timestamp: Date,
             },
         site_country: 
             {
                 source: String,
                 country: 
                     {
                         iso2: String,
                         name: String,
                         _id: String,
                     },
                 _id: String,
                 timestamp: Date,
             },
         site_address: 
             {
                 source: String,
                 string: String,
                 _id: String,
                 timestamp: Date,
             },
         site_address: Array,
         field: Boolean (true or false),
         transfers_query: Array,
         source_type: 
             {
                 p: Boolean (true or false),
                 c: Boolean (true or false)
             },
         company_count: Integer,
         contract_count: Integer,
         project_count: Integer,
         field_count: Integer,
         site_count: Integer,
         concession_count: Integer,
         transfer_count: Integer,
         production_count: Integer
     }
  ]
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/sites/50/0`

Response

HTTP Status Code 200

```
{
   count: 468,
   data: [
     {
         _id: "56fcd3d8be65cd01000bd7c9",
         site_name: ""Obuasi"",
         site_established_source: "56fcd3d8be65cd01000bd79c",
         description: String,
         _keywords: [
             "obuasi"
         ],
         site_status: 
             {
                 source: "56fcd3d8be65cd01000bd79c",
                 _id: "56fcd3d8be65cd01000bd7ca",
                 timestamp: "2015-01-01T00:00:00.000Z",
                 string: "production"
             },
         site_company_share: [ ],
         site_operated_by: [ ],
         site_commodity: [
             {
                 _id: "56fcd1e3be65cd01000bd278",
                 commodity_name: "Gold",
                 commodity_type: "mining",
                 commodity_id: "gold",
             },
             ...
         ],
         site_coordinates: 
             {
                 source: "56fcd3d8be65cd01000bd79c",
                 loc: [
                     6.197389,
                     -1.68703
                 ],
                 _id: "56fcd3d8be65cd01000bd7cc",
                 timestamp: "2016-03-31T07:29:38.779Z",
             },
         site_country: 
             {
                 source: "56fcd3d8be65cd01000bd79c",
                 country: 
                     {
                         iso2: "GH",
                         name: "Ghana",
                         _id: "56fcd1e4be65cd01000bd32e",
                     },
                 _id: "56fcd3d8be65cd01000bd7ce",
                 timestamp: "2016-03-31T07:29:38.779Z",
             },
         site_address: 
             {
                 source: "56fcd3d8be65cd01000bd79c",
                 string: "Obuasi",
                 _id: "56fcd3d8be65cd01000bd7cd",
                 timestamp: "2016-03-31T07:29:38.779Z"
             },
         site_aliases: [ ],
         field: false,
         transfers_query: [ 
             "56fcd3d8be65cd01000bd7c9"
         ],
         source_type: 
             {
                 p: false,
                 c: true
             },
         company_count: 0,
         contract_count: 0,
         project_count: 1,
         field_count: 0,
         site_count: 0,
         concession_count: 0,
         transfer_count: 17
     },
     ...
  ]
}
```
