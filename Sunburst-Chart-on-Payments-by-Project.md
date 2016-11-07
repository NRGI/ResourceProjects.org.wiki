Getting sunburst chart on payments by project data.

**Resource URI**

`transfers_by_gov`

**Response Attribute**

```
{
   data: [
       {
           children: [
                        {
                             name: String,
                             children: Array,
                             size: Integer
                        }
                     ],
           name: String,
           size: String,
           total_value: String
        }
   ],
   filters: [
       {
           company_selector: Object,
           currency_selector: Object,
           type_selector: Object,
           year_selector: Object
       }
   ],
   total: [
       {
           currency: String,
           total_value: String
       }
   ],
   transfers: [
       {
           _id: String,
           company: {
               _id: String,
               company_name: String
           },
           country: {
               iso2: String,
               name: String
           },
           project_site: {
               name: String,
               type: String
           },
           source: {
                _id: String,
                source_date: Date,
                source_name: String,
                source_type_id: String,
                source_url: String
           },
           transfer_type: String,
           transfer_unit: String,
           transfer_level: String,
           transfer_gov_entity: String,
           transfer_value: Integer,
           transfer_year: Integer,
           values: Integer
       }
   ]
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/transfers_by_gov`

Response

HTTP Status Code 200

```
{
   data: [
       {
           children: [
                        {
                             name: "<b>Payment to</b><br>Indonesia<br>81956.7 Million",
                             children: [
                                 {
                                     name: "<b>Payment to</b><br>Corporate<br>6.6 Million",
                                     size: 6600000  
                                 },
                                 ...
                             ],
                             size: 100000,
                        }
                     ],
           name: "<b>Payment to</b><br>Payments<br>323298.0 Million",
           size: "323298.0",
           total_value: "323298.0"
        }
   ],
   filters: [
       {
           company_selector: {
               580df23a8c2de3b25f97e91e: [
                   {  
                       _id: "580df23b8c2de3b25f97ea49",
                       company:{
                           _id: "580df23a8c2de3b25f97e91e",
                           company_aliases: [],
                           company_established_source: "580df2398c2de3b25f97e91b",
                           company_name: "Statoil Petroleum AS",
                           company_website: {
                               source: "580df2398c2de3b25f97e91b",
                               string: "http://www.statoil.com/",
                               timestamp: "2016-10-24T11:35:53.000Z"
                           },
                           countries_of_operation: [],
                           country_of_incorporation: [
                               {
                                   country: "580def92ca9ab2a23e01d5aa",
                                   source: "580df2398c2de3b25f97e91b",
                                   timestamp: "2016-10-24T11:35:53.000Z"
                               },
                               ...
                           ],
                           open_corporates_id: "no/990888213" 
                       },
                       country: {
                           _id: "580def92ca9ab2a23e01d5aa",
                           country_aliases: [],
                           iso2: "NO",
                           name: "Norway",
                       },
                       source: "580df2398c2de3b25f97e91b",
                       transfer_accounting_basis: "cash", 
                       transfer_audit_type:"company_payment",
                       transfer_type: "Taxes levied on the income, production or profits of companies",
                       transfer_unit: "NOK",
                       transfer_value: 88634800000,
                       transfer_year: 2014     
                   },
                   ...
               ],
               ...
           },
           currency_selector: {
               NOK: 190,
               USD: 549,
               xBBL: 34,
               xBOE: 1,
               xGJNG: 2
           },
           type_selector: {
               License fees, rental fees, entry fees, and other considerations for licenses and/or concessions: 119,
               Other: 57,
               Payments for infrastructure improvements: 19,
               Production entitlements (can be measured both in volumes ie. barrels and in value): 61,
               Royalties: 46,
               Signature, discovery and production bonuses: 11,
               Taxes levied on the income, production or profits of companies: 105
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
   ],
   transfers: [
       {
           _id: "580df23a8c2de3b25f97e9c7",
           company: {
               _id: "580df23a8c2de3b25f97e98d",
               company_name: "Halmahera Ii AS"
           },
           country: {
               iso2: "ID",
               name: "Indonesia"
           },
           project_site: {
               name: "Corporate",
               type: "project"
           },
           source: {
                _id: "580df2398c2de3b25f97e91b",
                source_date: "2015-01-01T00:00:00.000Z",
                source_name: "StatOil 2014 Report",
                source_type_id: "56e8733334442a3824141429",
                source_url: "http://www.statoil.com/no/InvestorCentre/AnnualReport/AnnualReport2014/Documents
                            /DownloadCentreFiles/01_KeyDownloads/2014%20Payments%20to%20governments.pdf"
           },
           transfer_type: "License fees, rental fees, entry fees, and other considerations for licenses and/or 
                          concessions",
           transfer_unit: "NOK",
           transfer_level: "country",
           transfer_gov_entity: "Production",
           transfer_value: 1900000,
           transfer_year: 2014,
           values: 6600000
       }
   ]
}
```
