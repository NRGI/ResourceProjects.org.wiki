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
            }     
         description: String,
         oo_concession_id: String,   
         oo_url_api: String,
         oo_url_wiki: String,
         oo_source_date: Date,
         oo_details: Object,
         concession_polygon: [
            {
               loc: Array,
               _id: String,
               timestamp: Date
            }   
         ],
         concession_type:[
            {
               source: String,
               string: String,
               _id: String,
               timestamp: String
            }     
         ],
         concession_commodity:[
            {
               _id: String,
               commodity_name: String,
               commodity_type: String,
               commodity_id: String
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
         concession_aliases: Array, 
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


`curl -GET http://resourceprojects.org/api/concessions/50/0`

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
            }     
         description: "<p>yes</p><p>no</p>",
         oo_concession_id: "junkid",   
         oo_url_api: "http://api.openoil.net/concession/BR/ES-M-525",
         oo_url_wiki: "http://repository.openoil.net/wiki/Brazil",
         oo_source_date: "2016-03-28T06:04:50.385Z",
         oo_details: 
            {             
               "Vencimento1º":"20.01.2012",
               "Operador":"Petrobras",
               "Observacao":"",
               "Contrato":"BM-ES-23",
               "Concessionários":"*Petrobras - 65%, Inpex - 15%, PTTEP Brasil - 20%"
            },
         concession_polygon: [
            {
               loc: [
                   11.748649323579226,
                   -17.210253839242714
               ],
               _id: "56f8c98288a7024614708fd5",
               timestamp: "2016-03-28T06:04:49.711Z"
            }   
         ],
         concession_type:[
            {
               source: "56747e060e8cc07115200ee6",
               string: "offshore",
               _id: "56f8c98288a7024614708fd8",
               timestamp: "2016-03-28T06:04:49.711Z"
            }     
         ],
         concession_commodity:[
            {
               _id: "56f8c98288a702461470903c",
               commodity_name: "Ferrochrome",
               commodity_type: "mining",
               commodity_id: "ferrochrome"
            }     
         ],
         concession_status: [
            {
               source: "56747e060e8cc07115200ee6",
               _id: "56f8c98288a7024614708fd9",
               timestamp: "2016-03-28T06:04:49.727Z",
               string: "exploration"
            }   
         ], 
         concession_company_share: Array, 
         concession_operated_by: Array,     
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
         concession_aliases: [
            "56a7d75bd9caddb614ab02b3",
            "56a7d75bd9caddb614ab02b4"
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