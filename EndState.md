
![Alt text](http://g.gravizo.com/svg?
@startuml;
BrandWebsites --> EnquiryRouter : Enquiries, Competition Entries;
EnquiryRouter --> MuleESB : All Enquiries, Competition Entries;
MuleESB --> CloserFCL : Brochure Req;
MuleESB --> CloserFCL : Customer Enq;
MuleESB --> SalesCloud : All Customer Data;
SalesCloud --> MarketingCloudDataExtensions : Customer Data & Preferences;
SalesCloud : Customer Data;
SalesCloud : Customer Booking Data;
SalesCloud : Customer Preferences;
SalesCloud : Competition Entries;
MarketingCloudDataExtensions --> [*];
SalesCloud --> RegionalMarketing : Customer Enq;
SalesCloud --> RegionalMarketing : Brochure Req;
OnlineBookings --> Starship : Customer Bookings;
Starship -> MuleESB: All Customer Data;
Starship : Transactional Booking Data;
PreferenceCenter --> MarketingCloud : Customer Data & Preference Updates;
MarketingCloudDataExtensions --> SalesCloud : Preference Updates;
MarketingCloudDataExtensions --> UnsubscribeFTP : Unhandled Unsubscribes;
UnsubscribeFTP --> MuleESB : Process Unmatched Unsub;
AdhocCampaigns --> SalesCloud : Newsletter Subs;
@enduml
)
