##User edits details in new preference center

![Alt text](http://g.gravizo.com/svg?
@startuml;
actor EmailRecipient;
participant PreferenceCenter;
participant MCDataExtensions;
participant SalesCloud;
boundary SalesforceSubscriptionUpdate;
EmailRecipient -> PreferenceCenter;
PreferenceCenter -> MCDataExtensions;
MCDataExtensions-> SalesCloud: Replicate;
SalesCloud ->> SalesforceSubscriptionUpdate;
@enduml
)
##User unsubscribes from legacy lists

![Alt text](http://g.gravizo.com/svg?
@startuml;
actor EmailRecipient;
participant MCLists;
participant FTPFile;
boundary FTPUnsubscribes;
EmailRecipient -->>  MCLists;
...;
MCLists ->> FTPFile;
...;
FTPFile ->> FTPUnsubscribes;
@enduml
)

## User unsubscribes by "Unsubscribe" email

![Alt text](http://g.gravizo.com/svg?
@startuml;
actor EmailRecipient;
participant MCDataExtensions;
participant FTPFile;
boundary FTPUnsubscribes;
EmailRecipient -->>  MCDataExtensions;
...;
MCDataExtensions ->> FTPFile;
...;
FTPFile ->> FTPUnsubscribes;
@enduml
)

## FTP Unsubscribes
![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary FTPFile;
participant Mule;
participant SalesCloud;
boundary SalesforceSubscriptionUpdate;
FTPFile -> Mule : Daily Download;
Mule -> SalesCloud : Custom API;
activate SalesCloud;
SalesCloud -> SalesforceSubscriptionUpdate: Update all instances of email address;
deactivate SalesCloud;
@enduml
)

##SalesForce subscription update

![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary SalesforceSubscriptionUpdate;
participant SalesCloud;
participant MarketingCloud;
SalesforceSubscriptionUpdate -> SalesCloud : Save updated preferences;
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
