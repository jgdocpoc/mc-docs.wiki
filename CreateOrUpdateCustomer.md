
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
Mule -> EnterpriseIdMapper : Find Existing Mapping;
activate EnterpriseIdMapper;
EnterpriseIdMapper -> Mule : Return Salesforce ID; 
deactivate EnterpriseIdMapper;
Mule -> Mule : Transform To SF Structure;
Mule -> SalesCloud : Upsert Contact;
deactivate Mule;
@enduml
)