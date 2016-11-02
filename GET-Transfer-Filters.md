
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
         currency_selector: 
             { 
                 transfer_unit: Count
             },
         year_selector: 
             {
                 transfer_year: Count
             }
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
         currency_selector: 
             { 
                 USD: 100,
                 ...
             },
         year_selector: 
             {
                 2015: 10,
                 ...
             }
      }
  ]
}
```
