![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant DupeBlocker;
participant SalesCloud;
ContactUpsert -> DupeBlocker;
DupeBlocker --> SalesCloud : Merge (update survivor, delete victim);
@enduml
)