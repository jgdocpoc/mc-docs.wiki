
![Alt text](http://g.gravizo.com/svg?
@startuml;
actor EmailRecipient;
participant PreferenceCenter;
participant MarketingCloud;
participant SalesCloud;
EmailRecipient -> PreferenceCenter: Update details in preference center;
PreferenceCenter -> MarketingCloud: Save updated preferences;
MarketingCloud -> SalesCloud: Use connector to push updates;
@enduml
)
