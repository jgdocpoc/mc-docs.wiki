
![Alt text](http://g.gravizo.com/svg?
@startuml;
actor EmailRecipient;
participant PreferenceCenter;
participant MarketingCloud;
participant SalesCloud;
boundary SubscriptionUpdate;
EmailRecipient -> PreferenceCenter: Update details in preference center;
PreferenceCenter -> MarketingCloud: Save updated preferences;
MarketingCloud -> SalesCloud: Use connector to push updates;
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
activate SalesCloud;
SubscriptionUpdate-> SalesCloud : Save updated preferences;
deactivate SalesCloud;
SalesCloud -> SalesCloud : Propagate preferences to duplicate email addresses;
...;
MarketingCloud -> SalesCloud : Poll for changed contacts;
activate SalesCloud;
SalesCloud ->> MarketingCloud : Use connector to push updates;
deactivate SalesCloud;
@enduml
)
