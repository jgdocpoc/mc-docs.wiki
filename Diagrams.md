

![Alt text](http://g.gravizo.com/svg?
@startuml;
actor Bob;
BrandWebsites --> EnquiryRouter : All Enquiries;
BrandWebsites : Brochure Requests;
BrandWebsites : Customer Enquiries;
EnquiryRouter --> CloserFCL : Brochure Req;
EnquiryRouter --> CloserFCL : Customer Enq;
EnquiryRouter --> MarketingCloudLists : Newsletter Req;
EnquiryRouter --> RegionalMarketing : Customer Enq;
MuleESB --> SalesCloud : All Passengers, Indirect Bookings;
SalesCloud : Customer Data;
MarketingCloudLists --> [*];
MarketingCloudLists : Customer Preferences;
OnlineBookings --> Starship : Customer Bookings;
Starship -> MuleESB: All Passengers, Indirect Bookings;
Starship : Booking Data;
BrandWebsites --> BrochureExtract : Brochure Req;
BrochureExtract --> RegionalMarketing : Brochure Req;
AdhocCampaigns --> MarketingCloudLists : Newsletter Subs;
@enduml
)
