![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant DupeBlocker;
participant SalesCloud;
participatn MarketingCloud;
ContactUpsert -> DupeBlocker;
DupeBlocker --> SalesCloud : Merge (update survivor, delete victim);
SalesCloud --> MarketingCloud : Replicate Changes;
@enduml
)