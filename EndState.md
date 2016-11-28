
![Alt text](http://g.gravizo.com/svg?
@startuml;
BrandWebsites --> EnquiryRouter : Enquiries, Competition Entries;
EnquiryRouter --> MuleESB : Enquiries, Competition Entries;
MuleESB --> CloserFCL : Brochure Req;
MuleESB --> CloserFCL : Customer Enq;
MuleESB --> SalesCloud : Customers & Bookings;
SalesCloud --> MarketingCloudDataExtensions : Customer Data & Preferences;
SalesCloud : Customer Data;
SalesCloud : Customer Booking Data;
SalesCloud : Customer Preferences;
SalesCloud : Sundry Customer Activities;
MarketingCloudDataExtensions --> [*];
SalesCloud --> RegionalMarketing : Customer Enq;
SalesCloud --> RegionalMarketing : Brochure Req;
OnlineBookings --> Starship : Passengers & Bookings;
Starship -> MuleESB: All Passengers And Bookings;
Starship : Bookings;
PreferenceCenter --> MarketingCloudDataExtensions : Customer Data & Preference Updates;
MarketingCloudDataExtensions --> SalesCloud : Customer Data & Preference Updates;
MarketingCloudDataExtensions --> UnsubscribeFTP : Unhandled Unsubscribes;
UnsubscribeFTP --> MuleESB : Unhandled Unsubscribes;
AdhocCampaigns --> SalesCloud : Newsletter Subs, Competition Entries;
@enduml
)
