##User edits details in new custom preference center

![Alt text](http://g.gravizo.com/svg?
@startuml;
actor EmailRecipient;
participant PreferenceCenter;
participant MCDataExtensions;
participant SalesCloud;
boundary SFSubscriptionUpdate;
EmailRecipient -> PreferenceCenter;
PreferenceCenter -> MCDataExtensions;
MCDataExtensions-> SalesCloud: Replicate;
SalesCloud ->> SFSubscriptionUpdate;
@enduml
)

##SalesForce subscription update

![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary SFSubscriptionUpdate;
participant SalesCloud;
participant MarketingCloud;
SFSubscriptionUpdate -> SalesCloud : Save updated preferences;
activate SalesCloud;
SalesCloud -> SalesCloud : Propagate preferences to duplicate email addresses;
deactivate SalesCloud;
...;
MarketingCloud -> SalesCloud : Poll for updated contacts;
activate SalesCloud;
SalesCloud --> MarketingCloud;
deactivate SalesCloud;
@enduml
)
