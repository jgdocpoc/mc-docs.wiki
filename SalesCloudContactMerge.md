
![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant SalesCloud;
participant DupeBlocker;
ContactUpsert -> SalesCloud;
SalesCloud --> DupeBlocker;
@enduml
)
