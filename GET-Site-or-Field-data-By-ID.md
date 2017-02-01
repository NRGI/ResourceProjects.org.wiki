It gives the data of site or field like title, country, commodities and so on.

**Resource URI**

`/sites/{id}`

**Resource Properties**

|Property|Description   |
|---|---|
|id |A string that uniquely identifies the site or field. |

**Response Attribute**

```
{
  companies: [
    {
      _id: String,
      company_name: String,
      company_groups: [
        {
          _id: String,
          company_group_name: String,
          company_group_record_established: String,
          country_of_incorporation: Array,
          company_group_aliases: Array
        }
      ]
    }
  ],
  transfers: [
    {
      _id: String,
      transfer_year: Integer,
      transfer_type: String,
      transfer_unit: String,
      transfer_value: Integer,
      transfer_label: String,
      transfer_level: String,
      country: {
        iso2:  String,
        name: String
      },
      company: {
        _id: String,
        company_name: String
      },
      proj_site: {
        _id: String,
        name: String,
        type: String
      }
    }
  ],
  production: [
    {
      _id: String,
      production_year: Integer,
      production_volume: Integer,
      production_unit: String,
      production_price: String,
      production_price_unit: String,
      production_level: String,
      country: String,
      production_commodity: {
        _id: String,
        commodity_name: String,
        commodity_id: String
      },
      proj_site: {
        _id: String,
        name: String,
        type: String
      }
    }
  ],
  errorList: []
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/sites/data/585bb9e78bb3aa000f2121c5`

Response

HTTP Status Code 200

```
{
  companies: [
    {
      _id: "585bb9098bb3aa000f21168f",
      company_name: "Starcrest",
      company_groups: [
        {
          _id: "585bb9088bb3aa000f211573",
          company_group_name: "Chrome Group",
          company_group_record_established: "585bb9088bb3aa000f21155b",
          country_of_incorporation: [],
          company_group_aliases: []
        }
      ]
    },
    {
      _id: "585bb9098bb3aa000f21168d",
      company_name: "South Atlantic Petroleum Ltd",
      company_groups: []
    }
  ],
  transfers: [
    {
      _id: "585bb7ea8bb3aa000f20b03c",
      transfer_year: 2015,
      transfer_type: "Fees",
      transfer_unit: "USD",
      transfer_value: 4716000,
      transfer_label: null,
      transfer_level: "project",
      country: {
        iso2: "PE",
        name: "Peru"
      },
      company: {
        _id: "585bb7df8bb3aa000f20adb1",
        company_name: "Glencore plc"
      },
      proj_site: {
        _id: "pe-cusc-xqvs9d",
        name: "Antapaccay",
        type: "project"
      }
    },
    {
      _id: "585bb7ea8bb3aa000f20b036",
      transfer_year: 2015,
      transfer_type: "Royalties",
      transfer_unit: "USD",
      transfer_value: 26728000,
      transfer_label: null,
      transfer_level: "project",
      country: {
        iso2: "PE",
        name: "Peru"
      },
      company: {
        _id: "585bb7df8bb3aa000f20adb1",
        company_name: "Glencore plc"
      },
      proj_site: {
        _id: "pe-cusc-xqvs9d",
        name: "Antapaccay",
        type: "project"
      }
    },
    {
      _id: "585bb7ea8bb3aa000f20b032",
      transfer_year: 2015,
      transfer_type: "Tax",
      transfer_unit: "USD",
      transfer_value: 54204000,
      transfer_label: null,
      transfer_level: "project",
      country: {
        iso2: "PE",
        name: "Peru"
      },
      company: {
        _id: "585bb7df8bb3aa000f20adb1",
        company_name: "Glencore plc"
      },
      proj_site: {
        _id: "pe-cusc-xqvs9d",
        name: "Antapaccay",
        type: "project"
      }
    }
  ],
  production: [
    {
      _id: "585bb9e99cf560e6b32e22fb",
      production_year: 2014,
      production_volume: 2144886,
      production_unit: "g",
      production_price: null,
      production_price_unit: null,
      production_level: "project",
      country: null,
      production_commodity: {
        _id: "5808851f5e0ba42fc79bd4af",
        commodity_name: "Gold",
        commodity_id: "gold"
      },
      proj_site: {
        _id: "pe-cusc-xqvs9d",
        name: "Antapaccay",
        type: "project"
      }
    },
    {
      _id: "585bb9e99cf560e6b32e22fa",
      production_year: 2014,
      production_volume: 32592,
      production_unit: "kg",
      production_price: null,
      production_price_unit: null,
      production_level: "project",
      country: null,
      production_commodity: {
        _id: "5808851f5e0ba42fc79bd4b8",
        commodity_name: "Silver",
        commodity_id: "silver"
      },
      proj_site: {
        _id: "pe-cusc-xqvs9d",
        name: "Antapaccay",
        type: "project"
      }
    },
    {
      _id: "585bb9e99cf560e6b32e22f9",
      production_year: 2014,
      production_volume: 167117,
      production_unit: "Metric tonne",
      production_price: null,
      production_price_unit: null,
      production_level: "project",
      country: null,
      production_commodity: {
        _id: "5808851f5e0ba42fc79bd46b",
        commodity_name: "Copper",
        commodity_id: "copper"
      },
      proj_site: {
        _id: "pe-cusc-xqvs9d",
        name: "Antapaccay",
        type: "project"
      }
    }
  ],
  errorList: []
}
```
