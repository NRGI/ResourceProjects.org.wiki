Getting list of the concessions limited by 2 parameters "limit" and "skip". To get the whole list, please set limit=0 and skip=0 (Resource URI: '/concessions/0/0')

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
         _id: Integer,
         concession_name: String,   
         concession_established_source:
            {
               _id: String,
               source_name: String,
               source_type: String,
               source_type_id: String,
               source_archive_url: String,
               source_notes: String,
               staged: Boolean,
               possible_duplicate: Boolean,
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
         concession_commodity:
            {
            }    
         
         
                 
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
}
```