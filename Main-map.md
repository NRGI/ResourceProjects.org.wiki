Getting main map.

**Resource URI**

`main_map`

**Response Attribute**

```
{
   count: Integer, 
   data: [
       {
           _id: String,
           country_aliases: Array,
           name: String,
           iso2: String,
           project_count: Integer,
           transfer_count: Integer
        }
   ],
   world: Topology
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/main_map`

Response

HTTP Status Code 200

```
{
   count: 52, 
   data: [
       {
           _id: "57d8a30b16026c0f0012bf76",
           country_aliases: [],
           name: "Algeria",
           iso2: "DZ",
           project_count: 4,
           transfer_count: 6
        }
   ],
   world: Topology
}
```