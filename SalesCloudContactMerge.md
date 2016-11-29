
![Alt text](http://g.gravizo.com/svg?
@startuml
boundary ContactUpsert;
participant SalesCloud;
participant DupeBlocker;
SalesCloud --> DupeBlocker;
DupeBlocker --> SalesCloud : Merge (update survivor, delete victim);
@enduml;
)
