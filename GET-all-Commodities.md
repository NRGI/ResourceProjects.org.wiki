Getting list of the commodities limited by 2 parameters "limit" and "skip".
To get the whole list, please set limit=0 and skip=0 (Resource URI: 'commodities/0/0')

**Resource URI**

`commodities/{limit}/{skip}`

**Resource Properties**

|Parameter|Description   |
|---|---|
|limit|It limit the search. Default is 50. Eg. commodities/50/0|
|skip|Offset of next page result. Default is 0. Eg. commodities/50/0|

**Response Attribute**

```
{
   count: Integer,
   data: 
     {
         {
             _id: String,
             commodity_name: String,
             commodity_type: String,
             commodity_id: String,
             commodity_aliases: Array,
             concessions: Integer,
             contracts: Integer,
             projects: Integer,
             sites: Integer,
             fields: Integer
         }
     }
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/commodities/50/0`

Response

HTTP Status Code 200

```
{
   count: 183,
   data: 
     {
         {
             _id: "56fcd1e3be65cd01000bd276",
             commodity_name: 3PGM+Au",
             commodity_type: "mining",
             commodity_id: "3pgm+au",
             commodity_aliases: [ ],
             concessions: 0,
             contracts: 0,
             projects: 0,
             sites: 0,
             fields: 0
         },
         ...
     }
}
```
