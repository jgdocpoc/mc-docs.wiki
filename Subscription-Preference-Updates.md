##User edits details in new custom preference center

![Alt text](http://g.gravizo.com/svg?
@startuml;
actor EmailRecipient;
participant PreferenceCenter;
participant MarketingCloudDataExtensions;
participant SalesCloud;
boundary SubscriptionUpdate;
EmailRecipient -> PreferenceCenter: Update details in preference center;
PreferenceCenter -> MarketingCloud: Save updated preferences;
MarketingCloudDataExtensions -> SalesCloud: Use connector to push updates;
...;
SalesCloud ->> SubscriptionUpdate;
@enduml
)

##Subscription update

![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary SubscriptionUpdate;
participant SalesCloud;
participant MarketingCloud;
SubscriptionUpdate-> SalesCloud : Save updated preferences;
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
