##Current state

![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant DupeBlockerOrDemandTools;
participant SalesCloud;
participant EnterpriseIdMapper;
participant MarketingCloud;
ContactUpsert ->> DupeBlockerOrDemandTools;
...;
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

![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant DupeBlockerOrDemandTools;
participant SalesCloud;
participant EnterpriseIdMapper;
participant MarketingCloud;
ContactUpsert ->> DupeBlockerOrDemandTools;
...;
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