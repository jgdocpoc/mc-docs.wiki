### As Is November 2016

This represents the As-Is view of the systems integrated as of the start of November 2016. This does not reflect any integration between marketing cloud and sales cloud, and still has Marketing Cloud as the source of truth for customer preferences.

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
MarketingCloud --> [*];
MarketingCloud : Customer Preferences;
OnlineBookings --> Starship : Customer Bookings;
Starship -> MuleESB: All Indirect Booking Data;
Starship : Customer Data;
Starship : Booking Data;
BrandWebsites --> BrochureExtract : Brochure Req;
BrochureExtract --> RegionalMarketing : Brochure Req;
AdhocCampaigns --> MarketingCloud : Newsletter Subs;
@enduml
)

