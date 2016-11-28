![Alt text](http://g.gravizo.com/svg?
@startuml;
BrandWebsites --> EnquiryRouter : All Enquiries;
BrandWebsites : Brochure Requests;
BrandWebsites : Customer Enquiries;
EnquiryRouter --> MuleESB : Newsletter Subs;
EnquiryRouter --> CloserFCL : Brochure Req;
EnquiryRouter --> CloserFCL : Customer Enq;
EnquiryRouter --> RegionalMarketing : Customer Enq;
MuleESB --> SalesCloud : All Customer Data;
SalesCloud --> MarketingCloud : Customer Data & Preferences;
SalesCloud : Customer Data;
SalesCloud : Customer Preferences;
MarketingCloud --> [*];
OnlineBookings --> Starship : Customer Bookings;
Starship -> MuleESB: All Customer Data;
Starship : Booking Data;
PreferenceCenter --> MarketingCloud : Customer Data & Preference Updates;
MarketingCloud --> SalesCloud : Customer Data & Preference Updates;
MarketingCloud --> UnsubscribeFTP : Unmatched Unsub;
UnsubscribeFTP --> MuleESB : Process Unmatched Unsub;
BrandWebsites --> BrochureExtract : Brochure Req;
BrochureExtract --> RegionalMarketing : Brochure Req;
AdhocCampaigns --> SalesCloud : Newsletter Subs;
@enduml
)