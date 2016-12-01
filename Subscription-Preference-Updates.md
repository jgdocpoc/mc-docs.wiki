

##Sales Cloud subscription update

When subscription preferences are updated in Sales Cloud, a couple of downstream processes are invoked.  All contacts with the same email address are updated with the new preferences; this is critical to honouring the subscription preference updates.  Also, the Marketing Cloud connector will replicate the new values to Marketing Cloud.

The activity in this diagram is referred to by other diagrams later on the page.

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



##User edits details in new preference center

As part of Amicus's scope of work, they will deliver a new, custom preference center which will allow the update of preferences directly to the data extensions.  Those updates will be replicated to Sales Cloud via the Marketing Cloud connector.

There is no customisation of Sales Cloud necessary to achieve this, but the updates via the connector will invoke downstream processes.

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

## FTP Unsubscribes

Some unsubscribe requests will not be handled by the Marketing Cloud connector.  They will instead be included in a file which can be retrieved from an FTP server and its updates replicated to Sales Cloud.  This diagram describes the process from after the file is created on the FTP server.

The activity in this diagram is referred to by other diagrams later on the page.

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
