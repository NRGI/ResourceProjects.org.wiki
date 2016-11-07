Getting tree map on payments by company.

**Resource URI**

`treemap`

**Response Attribute**

```
{
   data: [
       {
           children: [
                        {
                             name: String,
                             children: Array,
                             size: Integer,
                             value: Integer
                        }
                     ],
           name: String,
           size: String,
           total_value: String,
           value: String
        }
   ],
   filters: [
       {
           currency_selector: Object,
           year_selector: Object
       }
   ],
   total: [
       {
           currency: String,
           total_value: String
       }
   ]
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/treemap`

Response

HTTP Status Code 200

```
{
   data: [
       {
           children: [
                        {
                             name: "Kosmos Energy",
                             children: [
                                 { 
                                     _id: "581b5b59cab60b000f20d038",
                                     children: [
                                         {
                                             name: "License fees, rental fees, entry fees, and other considerations 
                                                    for licenses and/or concessions",
                                             size: 42000,
                                             value: 42000
                                         },
                                         ...
                                     ]
                                     name: "FEL 1/13",
                                     size: 50000,
                                     transfer_value: 50000,
                                     value: 50000  
                                 },
                                 ...
                             ],
                             size: 1199090,
                             value: 1199090
                        }
                     ],
           name: "Payments",
           size: 56296119249,
           total_value: "56296.1",
           value: "56296.1"
        }
   ],
   filters: [
       {
           currency_selector: {
               NOK: 190,
               USD: 549,
               xBBL: 34,
               xBOE: 1,
               xGJNG: 2
           },
           year_selector: {
               2009: 57,
               2010: 260,
               2011: 38,
               2014: 232,
               2015: 186
           } 
      }
   ],
   total: [
       {
           currency: "NOK",
           total_value: "236198.3"
       },
       ...
   ]
}
```
