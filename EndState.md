
![Alt text](http://g.gravizo.com/svg?
@startuml;
BrandWebsites --> EnquiryRouter : All Interaction Types;
EnquiryRouter --> MuleESB : All Interaction Types;
EnquiryRouter --> CloserFCL : Brochure Req;
EnquiryRouter --> CloserFCL : Customer Enq;
MuleESB --> SalesCloud : Customers, Interactions and Bookings;
SalesCloud --> MarketingCloudDataExtensions : Customer Data and Preferences;
SalesCloud : Customer Data;
SalesCloud : Customer Booking Data;
SalesCloud : Customer Preferences;
SalesCloud : Customer Interaction History;
MarketingCloudDataExtensions --> [*];
SalesCloud --> RegionalMarketing : Customer Enq;
SalesCloud --> RegionalMarketing : Brochure Req;
OnlineBookings --> Starship : Passengers and Bookings;
Starship -> MuleESB: All Passengers and Bookings;
Starship : Bookings;
PreferenceCenter --> MarketingCloudDataExtensions : Customer Data and Preference Updates;
MarketingCloudDataExtensions --> SalesCloud : Customer Data and Preference Updates;
MarketingCloudDataExtensions --> UnsubscribeFTP : Unhandled Unsubscribes;
UnsubscribeFTP --> MuleESB : Unhandled Unsubscribes;
AdhocCampaigns --> SalesCloud : New Customers and Interactions;
@enduml
)
