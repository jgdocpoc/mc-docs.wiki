
![Alt text](http://g.gravizo.com/svg?
@startuml;
BrandWebsites --> EnquiryRouter : All Enquiries;
EnquiryRouter --> MuleESB : All Enquiries;
MuleESB --> CloserFCL : Brochure Req;
MuleESB --> CloserFCL : Customer Enq;
MuleESB --> SalesCloud : All Customer Data;
SalesCloud --> MarketingCloud : Customer Data & Preferences;
SalesCloud : Customer Data;
SalesCloud : Customer Booking Data;
SalesCloud : Customer Preferences;
MarketingCloud --> [*];
SalesCloud --> RegionalMarketing : Customer Enq;
SalesCloud --> RegionalMarketing : Brochure Req;
OnlineBookings --> Starship : Customer Bookings;
Starship -> MuleESB: All Customer Data;
Starship : Transactional Booking Data;
PreferenceCenter --> MarketingCloud : Customer Data & Preference Updates;
MarketingCloud --> SalesCloud : Preference Updates;
MarketingCloud --> UnsubscribeFTP : Unmatched Unsub;
UnsubscribeFTP --> MuleESB : Process Unmatched Unsub;
AdhocCampaigns --> SalesCloud : Newsletter Subs;
@enduml
)
