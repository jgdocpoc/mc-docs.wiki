![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant DupeBlocker;
participant SalesCloud;
participant EnterpriseIdMap;
participant MarketingCloud;
ContactUpsert -> DupeBlocker;
...;
DupeBlocker ->> SalesCloud : Merge (update survivor, delete victim);
activate SalesCloud;
SalesCloud -> SalesCloud : Record Merge History;
SalesCloud -> SalesCloud : Merge Preferences;
SalesCloud -> SalesCloud : Replicate Preferences For Email Address;
deactivate SalesCloud;
...;
activate EnterpriseIdMap;
EnterpriseIdMap -> SalesCloud : Poll For Merges;
SalesCloud --> EnterpriseIdMap : Replicate Merges;
deactivate EnterpriseIdMap;
...;
SalesCloud ->> MarketingCloud : Replicate Changes;
@enduml
)