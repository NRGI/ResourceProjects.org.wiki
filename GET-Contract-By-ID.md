It gives the data of contract like contract title, concessions, country and so on.

**Resource URI**

`/contract/{id}`

**Resource Properties**

|Property|Description   |
|---|---|
|id |A string that uniquely identifies the contract. |

**Response Attribute**

```
{
  _id: Integer,
  contract_id: String,
  rc_info: 
    {
      contract_name: String,
      contract_country:
        {
          code: String,
          name: String
        },
      contract_commodity: Array,
      contract_type: Array
    },
  commodities: Array,
  commodity: Array,
  concessions: [
    {
      _id: Integer,
      concession_name: String,
      concession_country:
        {
          iso2: String,
          name: String,
          _id: Integer,
          country_aliases: Array
        },
      concession_type: 
        {
          source: Integer,
          string: String,
          _id: Integer,
          timestamp: Date
        },
      concession_commodities: [
        {
          source: Integer,
          commodity: 
            {
              commodity_name: String,
              commodity_type: String,
              commodity_id: String,
              _id: Integer,
              commodity_aliases: Array
            },
          _id: Integer,
          timestamp: Date
        }
      ],
      concession_status: [
        {
          source: Integer,
          _id: Integer,
          timestamp: Date,
          string: String
        }
      ],
      concession_polygon: [
        {
          loc: Array,
          _id: Integer,
          timestamp: Date
        }
      ]
    },
  ],
  location: [
    {
      lat: Number,
      lng: Number,
      message: String,
      timestamp: Date,
      type: String,
      id: String
  }
]
```
