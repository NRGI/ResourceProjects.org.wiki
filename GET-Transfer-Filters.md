
**Resource URI**

`transfer_filters/{country}`

**Resource Properties**

|Parameter|Description   |
|---|---|
|country| Boolean parameter. Value "true" returns list with transfer_level='country', value "false" returns list with transfer_level!='country'|


**Response Attribute**

```
{
   filters: [
     {
         currency_selector: [
             { 
                 _id: String,
                 name: String,
             }
         ],
         company_selector: [
             {
                 _id: String,
                 name: String,
             }
         ],
         country_selector: [
             {
                 _id: String,
                 name: String,
             }
         ],
         type_selector: [
             {
                 _id: String,
                 name: String,
             }
         ],
         year_selector: [
             {
                 _id: String,
                 name: String,
             }
         ]
      }
  ]
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/transfer_filters/false`

Response

HTTP Status Code 200

```
{
   filters: [
     {
         currency_selector: [
             { 
                 _id: "EUR",
                 name: "EUR",
             },
             ...
         ],
         company_selector: [
             {
                 _id: "585bbabe8bb3aa000f2122eb",
                 name: "Kazmunaigas Exploration Production",
             },
             ...
         ],
         country_selector: [
             {
                 _id: "5808851f5e0ba42fc79bd597",
                 name: "Lesotho",
             }
         ],
         type_selector: [
             {
                 _id: "Dividends",
                 name: "Dividends",
             },
             ...
         ],
         year_selector: [
             {
                 _id: 2015,
                 name: 2015,
             },
             ...
         ]
      }
  ]
}
```
