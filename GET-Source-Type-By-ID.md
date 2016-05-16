It gives the data of source type like source type title, url type, examples and so on.

**Resource URI**

`/sourcetypes/{id}`

**Resource Properties**

|Property|Description   |
|---|---|
|id |A string that uniquely identifies the source type. |

**Response Attribute**

```
{
    _id: String,
    source_type_name: String,
    source_type_id: String,
    source_type_authority: String,
    source_type_examples: String,
    source_type_url_type: String,
    source_type_display: Boolean (true or false)
}   
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/sourcetypes/56e8733334442a3824141429`

Response

HTTP Status Code 200

```
{
    _id: "56e8733334442a3824141429",
    source_type_name: "Norway Mandatory payment disclosure",
    source_type_id: "nodis",
    source_type_authority: "disclosure",
    source_type_examples: "Mandatory company disclosure (eg. 
         http://www.detnor.no/wp-content/uploads/2015/03/DETNOR-Annual-Report-2014.pdf?d5b1f2 )",
    source_type_url_type: "Direct link to data in PDF report",
    source_type_display: true 
}   
```
