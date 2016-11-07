# Overview
The Resource Projects API is a RESTful webservice that returns JSON data.

API Endpoint: http://resourceprojects.org/api/

# Routes
[[GET all Contracts | GET all Contracts]] `contracts/{limit}/{skip}`

[[GET Contract By ID | GET Contract By ID]] `contracts/{id}`

[[GET all Concessions | GET all Concessions]] `concessions/{limit}/{skip}`

[[GET Concession By ID | GET Concession By ID]] `concessions/{id}`

[[GET all Projects | GET all Projects]] `projects/{limit}/{skip}`

[[GET Project By ID | GET Project By ID]] `projects/{id}`

[[GET all Companies | GET all Companies]] `companies/{limit}/{skip}`

[[GET Company ID | GET Company ID]] `companies/{id}`

[[GET Company By ID | GET Company By ID]] `companydata/{id}`

[[GET all Company Groups| GET all Company Groups]] `companyGroups/{limit}/{skip}`

[[GET Company Group ID | GET Company Group ID]] `companyGroups/{id}`

[[GET Company Group By ID | GET Company Group By ID]] `companyGroupData/{id}`

[[GET all Commodities | GET all Commodities]] `commodities/{limit}/{skip}`

[[GET Commodity By ID | GET Commodity By ID]] `commodities/{id}`

[[GET all Countries | GET all Countries]] `countries/{limit}/{skip}`

[[GET Country ID | GET Country ID]] `countries/{id}`

[[GET Country By ID | GET Country By ID]] `countrycommodity/{id}`

[[GET all Sources | GET all Sources]] `sources/{limit}/{skip}`

[[GET Source By ID | GET Source By ID]] `sources/{id}`

[[GET all Source Types| GET all Source Types]] `sourcetypes/{limit}/{skip}`

[[GET all Sites or Fields | GET all Sites or Fields]] `sites/{limit}/{skip}/{field}`

[[GET Site or Field By ID | GET Site or Field By ID]] `sites/{id}`

[[GET Site Map | GET Site Map]] `sites/map/{field}`

[[GET Companies Table | GET Companies Table]] `company_table/{type}/{id}`

[[GET Projects Table | GET Projects Table]] `project_table/{type}/{id}`

[[GET Productions Table | GET Productions Table]] `prod_table/{type}/{id}` OR if type='country' `prod_table/country/{iso2}`

[[GET Payments Table | GET Payments Table]] `transfer_table/{type}/{id}` OR if type='country' `prod_table/country/{iso2}`

[[GET Sources Table | GET Sources Table]] `source_table/{type}/{id}`

[[GET Sites Table | GET Sites Table]] `site_table/{type}/{id}`

[[GET Contracts Table | GET Contracts Table]] `contract_table/{type}/{id}`

[[GET Concessions Table | GET Concessions Table]] `concession_table/{type}/{id}`

[[GET Coordinates | GET Coordinates]] `coordinate/{type}/{id}`

[[POST Source Type | POST Source Type ]] `sourcetypes`

[[PUT Source Type | PUT Source Type ]] `sourcetypes`

[[DELETE Source Type | DELETE Source Type ]] `sourcetypes`

[[GET All Users | GET All Users ]] `users`

[[GET User By ID | GET User By ID ]] `users/{id}`

[[POST User | POST User ]] `users`

[[PUT User | PUT User ]] `users`

[[DELETE User | DELETE User ]] `users/{id}`
  
[[Login | Login ]] `login`

[[Logout | Logout ]] `logout`

[[About | About ]] `about`

[[Glossary | Glossary ]] `glossary`

[[Landing | Landing ]] `landing`

[[GET lists total # of varified, context and disclosure projects | GET lists total # of varified, context and disclosure projects]] `summary_stats`

[[GET sum of payment records | GET sum of payment records]] `sum_of_payments`

[[GET latest 10 additons Projects and Sources | GET latest 10 additons Projects and Sources]] `last_added`

[[GET Payments | GET Payments]] `payments`

[[GET Projects | GET Projects]] `all_projects`

[[GET Transfer Filters | GET Transfer Filters]] `transfer_filters/{country}`

[[GET Payments by Project | GET Payments by Project]] `transfers/{limit}/{skip}`

[[GET Payments by Recipient | GET Payments by Recipient]] `transfersGov/{limit}/{skip}`

[[GET Duplicates | GET Duplicates]] `duplicates/{type}/{limit}/{skip}`

[[ Resolve | Resolve]] `resolve/{type}`

[[ Sunburst Chart on Payments by Recipient | Sunburst Chart on Payments by Recipient]] `transfer_by_gov`

[[ Sunburst Chart on Payments by Project | Sunburst Chart on Payments by Project]] `transfers`

[[ Treemap on Payments by Company | Treemap on Payments by Company]] `treemap`

[[ Pie Chart | Pie Chart]] `pie_chart?{transfer_unit}&{transfer_year}`

[[ Delete all data | Delete all data]] `destroy`

[[ Main map | Main map]] `main_map`

[[GET Datasets | GET Datasets]] `datasets/{limit}/{skip}`

[[GET Datasets By ID | GET Datasets By ID]] `datasets/{id}`

[[GET Reporting | GET Reporting]] `admin/etl/datasets/{dataset_id}/actions/{action_id}/report`

[[Create a dataset | Create a dataset]] `datasets` 

[[Start an ETL step | Start an ETL step]] `datasets/{id}/actions` 

[[GET test data | GET test data]] `testdata` 
