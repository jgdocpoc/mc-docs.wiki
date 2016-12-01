When a booking is created through any source, the passengers on the booking are replicated through to Sales Cloud.  Using the same mechanism, any updates to a customer's details in the context of a booking are also replicated to Sales Cloud.

This process remains unchanged at a high level for this project.  The additional capabilities are achieved by adding attributes representing subscription preferences to the customer data, allowing a passenger booking a trip to subscribe at the same time.


## As is Nov 2016 AND will be Jan 2017
![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary NewOrChangedContact;
participant StarshipCore;
participant Mule;
participant EnterpriseIdMapper;
participant SalesCloud;
participant DupeBlocker;
boundary ContactMergeProcess;
NewOrChangedContact ->> StarshipCore;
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