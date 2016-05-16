Getting list of the companies limited by 2 parameters "limit" and "skip".
To get the whole list, please set limit=0 and skip=0 (Resource URI: 'companies/0/0')

**Resource URI**

`companies/{limit}/{skip}`

**Resource Properties**

|Parameter|Description   |
|---|---|
|limit|It limit the search. Default is 50. Eg. companies/50/0|
|skip|Offset of next page result. Default is 0. Eg. companies/50/0|

**Response Attribute**

```
{
    count: Integer,
    data: [
        {
            _id: String,
            company_name: String,
            company_established_source: String,
            company_website: [             
                {
                    source: String,
                    string: String,
                    _id: String,
                    timestamp: Date,
                 }
             ],
             description: String,
             open_corporates_id: String,
             companies_house_id: String,
             countries_of_operation: [
                 {
                     source: String,
                     country: 
                         { 
                             iso2: String,
                             name: String,
                             _id: String,
                         },
                     _id: String,
                     timestamp: Date
                 }
             ],
             country_of_incorporation: [
                 {
                     source: String,
                     country: 
                         { 
                             iso2: String,
                             name: String,
                             _id: String,
                         },
                     _id: String,
                     timestamp: Date
                 }
             ],
             company_aliases: [
                 {
                     _id: String,
                     alias: String
                 }
             ],
             company_groups: [
                 {
                     _id: String,
                     company_group_name: String
                 }
             ],
             company_commodity: [
                 {
                     _id: String,
                     commodity_name: String,
                     commodity_type: String,
                     commodity_id: String
                 }
             ],
             transfers_query: Array,
             project_count: Integer,
             site_count: Integer,
             concession_count: Integer,
             contract_count: Integer,
             field_count: Integer,
             transfer_count: Integer
        }
    ]
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/companies/50/0`

Response

HTTP Status Code 200

```
{
    count: 1037,
    data: [
        {
            _id: "56fcd522641ff90100863140",
            company_name: "Bendon Internationa Ltd",
            company_established_source: "56fcd522641ff901008630cc",
            company_website: [             
                {
                    source: "56747e060e8cc07115200ee5",
                    string: "http://google.com",
                    _id: "56f8c98288a70246147090c9",
                    timestamp: "2016-03-28T06:04:49.711Z",
                 }
             ],
             description: "<p>yes</p><p>no</p>",
             open_corporates_id: "gb/06774082",
             companies_house_id: "03323845",
             countries_of_operation: [
                 {
                     source: "56747e060e8cc07115200ee5",
                     country: 
                         { 
                             iso2: "AD",
                             name: "Andorra",
                             _id: "56f8c98288a7024614708e98",
                         },
                     _id: 56f8c98288a70246147090ca",
                     timestamp: "2016-03-28T06:04:49.711Z"
                 }
             ],
             country_of_incorporation: [
                 {
                     source: String,
                     country: 
                         { 
                             iso2: "MX",
                             name: "Mexico",
                             _id: "56f8c98288a7024614718e98",
                         },
                     _id: "56f8c98288a70246147090cc",
                     timestamp: "2016-03-28T06:04:49.711Z"
                 }
             ],
             company_aliases: [
                 {
                     _id: "56a7d55eb04a1f2214b7b1dd",
                     alias: "company one aaa"
                 }
             ],
             company_groups: [
                 {
                     _id: "56a14d8ee47b92f110ce9a58",
                     company_group_name: "Exxon"
                 }
             ],
             company_commodity: [
                 {
                     _id: "56fcd1e3be65cd01000bd278",
                     commodity_name: "Gold",
                     commodity_type: "mining",
                     commodity_id: "gold"
                 }
             ],
             transfers_query: [
                 "56fcd522641ff90100863140"
             ],
             project_count: 1,
             site_count: 0,
             concession_count: 0,
             contract_count: 0,
             field_count: 0,
             transfer_count: 0
        },
        ...
    ]
}
```
