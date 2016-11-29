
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
alt Source ID and Salesforce ID Provided;
Mule -> EnterpriseIdMapper;
activate EnterpriseIdMapper;
note right : Map Source ID to Salesforce ID;
deactivate EnterpriseIdMapper;
end;
Mule -> Mule;
deactivate Mule;
@enduml
)