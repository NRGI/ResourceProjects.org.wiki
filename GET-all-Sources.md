Getting list of the sources limited by 2 parameters "limit" and "skip".
To get the whole list, please set limit=0 and skip=0 (Resource URI: 'sources/0/0')

**Resource URI**

`sources/{limit}/{skip}`

**Resource Properties**

|Parameter|Description   |
|---|---|
|limit|It limit the search. Default is 50. Eg. sources/50/0|
|skip|Offset of next page result. Default is 0. Eg. sources/50/0|

**Response Attribute**

```
{
   count: Integer,
   data: 
     {
         {
             _id: String,
             source_name: String,
             source_type_id: String,
             source_url: String,
             source_archive_url: String,
             source_notes: String,
             staged: Boolean (true or false),
             possible_duplicate: Boolean (true or false),
             create_date: Date,
             create_author: Array,
             retrieve_date: Date,
             source_date: Date,
             projects: Integer
         }
     }
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/contracts/ocds-591adf-GH1577304824RC`

Response

HTTP Status Code 200

```
{
   count: 74,
   data: 
     {
         {
             _id: "571654330ef3fc0100672a6e",
             source_name: "2015 Total mandatory disclosure",
             source_type_id: "56e8736944442a3824141429",
             source_url: "https://www.sec.gov/Archives/edgar/data/879764/000119312516506029/d83747d20f.htm",
             source_archive_url: "",
             source_notes: "",
             staged: true,
             possible_duplicate: false,
             create_date: "2016-04-19T15:52:19.494Z",
             create_author: [ ],
             retrieve_date: "2016-04-10T00:00:00.000Z",
             source_date: "2016-04-10T00:00:00.000Z",
             projects: 0
         },
         ...
     }
}
```
