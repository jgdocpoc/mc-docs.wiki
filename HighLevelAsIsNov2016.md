![Alt text](http://g.gravizo.com/svg?
@startuml;
BrandWebsites --> EnquiryRouter : All Enquiries;
BrandWebsites : Customer Enquiries;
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
AdhocCampaigns --> MarketingCloudLists : Newsletter Subs;
@enduml
)