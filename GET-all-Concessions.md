Getting list of the concessions limited by 2 parameters "limit" and "skip". To get the whole list, please set limit=0 and skip=0 (Resource URI: 'concessions/0/0')

**Resource URI**

`concessions/{limit}/{skip}`

**Resource Properties**

|Parameter|Description   |
|---|---|
|limit|It limit the search. Default is 50. Eg. concessions/50/0|
|skip|Offset of next page result. Default is 0. Eg. concessions/50/0|

**Response Attributes**

```
{  
   count: Integer,
   data: [  
      {  
         _id: String,
         concession_name: String,   
         concession_established_source:
            {
               _id: String,
               source_name: String,
               source_type: String,
               source_type_id: String,
               source_archive_url: String,
               source_notes: String,
               staged: Boolean (true or false),
               possible_duplicate: Boolean (true or false),
               create_date: Date,
               create_author: Array,
               retrieve_date: Date,
               source_date: Date,
            },
         concession_commodity:[
            {
               _id: String,
               commodity_name: String,
               commodity_type: String,
               commodity_id: String
            }     
         ], 
         concession_country: [
            {
               source: String,
               _country: 
                  {
                     iso2: String,
                     name: String,
                     _id: String
                  },
               _id: String,
               timestamp: Date
            }   
         ],       
         transfers_query: Array
         source_type: Object,
         project_count: Integer,
         company_count: Integer,
         site_count: Integer,
         field_count: Integer,
         contract_count: Integer,
         transfer_count: Integer,   
         production_count: Integer    
      }
   ]
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/concessions/50/0`

Response

HTTP Status Code 200

```
{  
   count: 3,
   data: [  
      {  
         _id: "56a2b8236e585b7316655794",
         concession_name: "Block A",   
         concession_established_source:
            {
               _id: "56747e060e8cc07115200ee6",
               source_name: "source 3",
               source_type: "source id 3",
               source_type_id: "56e8736944442a3824141429",
               source_archive_url: "google.com",
               source_notes: "notes notes notes notes notes 
                              notes notes notes notes notes 
                              notes notes notes notes",
               staged: true,
               possible_duplicate: false,
               create_date: "2016-05-12T07:39:08.723Z",
               create_author: [ "569976c21dad48f614cc8126" ],
               retrieve_date: "2016-05-12T07:39:08.723Z",
               source_date: "2016-05-12T07:39:08.723Z",
            },     
         concession_commodity:[
            {
               _id: "56f8c98288a702461470903c",
               commodity_name: "Ferrochrome",
               commodity_type: "mining",
               commodity_id: "ferrochrome"
            }     
         ],   
         concession_country: [
            {
               source: "56747e060e8cc07115200ee6",
               _country: 
                  {
                     iso2: "AD",
                     name: "Andorra",
                     _id: "56f8c98288a7024614708e98",
                  },
               _id: "56f8c98288a7024614708fda",
               timestamp: "2016-03-28T06:04:49.711Z"
            }   
         ],       
         transfers_query: [
            "56a2b8236e585b7316655794",
            "56a930f41b5482a31231ef43",
            "56a930f41b5482a31231ef42",
            "56eb117c0007bf5b2a3e4b76"
         ]
         source_type: 
             {
                 "p":true,
                 "c":false
             },
         project_count: 3,
         company_count: 2,
         site_count: 1,
         field_count: 0,
         contract_count: 2,
         transfer_count: 60,   
         production_count: 5    
      },
      ...
   ]
}
```