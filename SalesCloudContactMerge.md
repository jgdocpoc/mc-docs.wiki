![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant DupeBlocker_DemandTools;
participant SalesCloud;
participant EnterpriseIdMapper;
participant MarketingCloud;
ContactUpsert -> DupeBlocker_DemandTools;
...;
DupeBlocker_DemandTools ->> SalesCloud : Merge (update survivor, delete victim);
activate SalesCloud;
SalesCloud -> SalesCloud : Record Merge History;
SalesCloud -> SalesCloud : Merge Preferences;
SalesCloud -> SalesCloud : Replicate Preferences For Email Address;
deactivate SalesCloud;
...;
EnterpriseIdMapper -> SalesCloud : Poll For Merges;
activate EnterpriseIdMapper;
note left of EnterpriseIdMapper : Replicate Preferences;
SalesCloud --> EnterpriseIdMapper;
deactivate EnterpriseIdMapper;
...;
SalesCloud ->> MarketingCloud : Replicate Changes;
@enduml
)