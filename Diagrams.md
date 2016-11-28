

![Alt text](http://g.gravizo.com/svg?
@startuml;
BrandWebsites --> EnquiryRouter : All Enquiries;
BrandWebsites : Brochure Requests;
BrandWebsites : Customer Enquiries;
EnquiryRouter --> CloserFCL : Brochure Req;
EnquiryRouter --> CloserFCL : Customer Enq;
EnquiryRouter --> MarketingCloud : Newsletter Req;
EnquiryRouter --> RegionalMarketing : Customer Enq;
MuleESB --> SalesCloud : All Indirect Booking Data;
SalesCloud : Customer Data;
MarketingCloud --> [*];
MarketingCloud : Customer Preferences;
OnlineBookings --> Starship : Customer Bookings;
Starship -> MuleESB: All Indirect Booking Data;
Starship : Booking Data;
BrandWebsites --> BrochureExtract : Brochure Req;
BrochureExtract --> RegionalMarketing : Brochure Req;
AdhocCampaigns --> MarketingCloud : Newsletter Subs;
@enduml
)
