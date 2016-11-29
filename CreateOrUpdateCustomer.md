
![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant StarshipCore;
participant Mule;
participant EnterpriseIdMapper;
participant SalesCloud;
boundary DupeBlocker;
ContactUpsert ->> StarshipCore;
StarshipCore ->> Mule : Canonical Customer;
activate Mule;
Mule -> EnterpriseIdMapper : Find Existing Mapping;
activate EnterpriseIdMapper;
EnterpriseIdMapper --> Mule : Return Salesforce ID; 
deactivate EnterpriseIdMapper;
Mule -> Mule : Transform To SF Structure;
Mule -> SalesCloud : Upsert Contact;
SalesCloud --> Mule : Return New ID;
group If New Contact;
Mule -> EnterpriseIdMapper : Create New Mapping;
end;
deactivate Mule;
...;
Mule ->> DupeBlocker : Deduplicate;
@enduml
)