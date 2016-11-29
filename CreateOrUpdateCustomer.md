
![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant StarshipCore;
participant Mule;
participant EnterpriseIdMapper;
participant SalesCloud;
ContactUpsert ->> StarshipCore;
StarshipCore ->> Mule : Canonical Customer;
activate Mule;
Mule -> EnterpriseIdMapper;
activate EnterpriseIdMapper;
note right : Map Source ID to Salesforce ID;
deactivate EnterpriseIdMapper;
Mule -> Mule;
deactivate Mule;
@enduml
)