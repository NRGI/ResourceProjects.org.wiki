Getting list of the source types limited by 3 parameters "limit", "skip" and "display".
To get the whole list, please set limit=0, skip=0 and display=false (Resource URI: 'sourcetypes/0/0/false')

**Resource URI**

`sourcetypes/{limit}/{skip}/{display}`

**Resource Properties**

|Parameter|Description   |
|---|---|
|limit|It limit the search. Default is 50. Eg. sourcetypes/50/0/true|
|skip|Offset of next page result. Default is 0. Eg. sourcetypes/50/0/true|
|display| Value "true" returns only those source types that has parameter display == true. value "false" returns all source types(used at admin page)|

**Response Attribute**

```
{
    count: Integer,
    data: [
        {
            _id: String,
            source_type_authority: String,
            source_type_display: Boolean (true or false),
            source_type_id: String,
            source_type_name: String
         }
    ] 
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/sourcetypes/50/0/true`

Response

HTTP Status Code 200


```
{
    count: 17,
    data: [
        {
            _id: "56e873691d1d2a3824141431",
            source_type_authority: "non-authoritative",
            source_type_display: true,
            source_type_id: "companydb",
            source_type_name: "Company database"
         },
         ...
    ] 
}
```