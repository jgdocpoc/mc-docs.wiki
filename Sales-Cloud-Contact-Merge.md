##Current state

The only complexity around merging contacts currently is that the mappings of ids from external systems (Starship only at the moment) need to be updated when Salesforce IDs disappear during a merge.

![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
...;
participant DupeBlockerOrDemandTools;
participant SalesCloud;
participant EnterpriseIdMapper;
ContactUpsert ->> DupeBlockerOrDemandTools;
DupeBlockerOrDemandTools ->> SalesCloud : Merge (update survivor, delete victim);
activate SalesCloud;
group Contact Trigger;
SalesCloud -> SalesCloud : Record Merge History;
end;
deactivate SalesCloud;
...;
EnterpriseIdMapper -> SalesCloud : Poll For Merge History;
activate EnterpriseIdMapper;
note left of EnterpriseIdMapper : Replicate Merge History;
SalesCloud --> EnterpriseIdMapper;
deactivate EnterpriseIdMapper;
...;
@enduml
)


##Will be Jan 2017

The replication of updates to Marketing Cloud is new functionality, but will be covered by the Marketing Cloud Connector as implemented by Amicus.  All other additional requirements are within the area represented as the "Contact Trigger" on this diagram.  They include:

* The application of preference merging rules where they are too complex for DupeBlocker
* The replication of preference updates to all Sales Cloud contact records with the same email address
* Deactivating associated subscriptions in Marketing Cloud where a contact is deleted

![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
...;
participant DupeBlockerOrDemandTools;
participant SalesCloud;
participant EnterpriseIdMapper;
participant MarketingCloud;
ContactUpsert ->> DupeBlockerOrDemandTools;
DupeBlockerOrDemandTools ->> SalesCloud : Merge (update survivor, delete victim);
activate SalesCloud;
group Contact Trigger;
SalesCloud -> SalesCloud : Record Merge History;
SalesCloud -> SalesCloud : Merge Preferences;
SalesCloud -> SalesCloud : Replicate Preferences For Email Address;
SalesCloud -> MarketingCloud : Deactivate Deleted Subscriptions;
end;
deactivate SalesCloud;
...;
EnterpriseIdMapper -> SalesCloud : Poll For Merge History;
activate EnterpriseIdMapper;
note left of EnterpriseIdMapper : Replicate Merge History;
SalesCloud --> EnterpriseIdMapper;
deactivate EnterpriseIdMapper;
...;
SalesCloud ->> MarketingCloud : Replicate Changes;
@enduml
)