## As is Nov 2016 AND will be Jan 2017
![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant StarshipCore;
participant Mule;
participant EnterpriseIdMapper;
participant SalesCloud;
participant DupeBlocker;
boundary ContactMergeProcess;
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
DupeBlocker -> Mule : Find Duplicates;
activate DupeBlocker;
Mule --> DupeBlocker;
DupeBlocker ->> ContactMergeProcess : Merge Duplicates;
deactivate DupeBlocker;
@enduml
)