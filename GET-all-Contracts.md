**Resource URI**

`contracts/{limit}/{skip}`

**Resource Properties**

|Parameter|Description   |
|---|---|
|limit|It limit the search. Default is 50. Eg. contracts/50/0|
|skip|Offset of next page result. Default is 0. Eg. contracts/50/0|

**Response Attributes**

```
{  
   count:Integer,
   data:[  
      {  
         _id:Integer,
         contract_id:String,
         rc_info:[
            {
               contract_name:String,
               contract_country:
                  {
                     code:String,
                     name:String
                  },
               contract_commodity:Array,  
               contract_type:Array
            }
         ],
         commodities:Array
         commodity: 
            [
               {
                  commodity_name:String,
                  commodity_type:String,
                  _id:Integer,
                  commodity_id:String
               }
            ],   
         projects:Integer,
         sites:Integer,
         fields:Integer        
      }
   ]
}
```
