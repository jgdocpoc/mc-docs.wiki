![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant DupeBlocker;
participant SalesCloud;
participant MarketingCloud;
ContactUpsert -> DupeBlocker;
...;
DupeBlocker ->> SalesCloud : Merge (update survivor, delete victim);
activate SalesCloud;
SalesCloud -> SalesCloud : Create Merge History;
SalesCloud -> SalesCloud : Merge Preferences;
deactivate SalesCloud;
...;
SalesCloud ->> MarketingCloud : Replicate Changes;
@enduml
)