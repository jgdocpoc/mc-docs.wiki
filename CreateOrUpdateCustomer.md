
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
alt Salesforce ID Provided;
Mule -> EnterpriseIdMapper;
end;
Mule -> Mule;
deactivate Mule;
@enduml
)