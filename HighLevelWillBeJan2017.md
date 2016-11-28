![Alt text](http://g.gravizo.com/svg?
@startuml;
BrandWebsites --> EnquiryRouter : All Enquiries;
BrandWebsites : Brochure Requests;
BrandWebsites : Customer Enquiries;
EnquiryRouter --> MuleESB : Newsletter Subs, Competition Entries;
EnquiryRouter --> CloserFCL : Brochure Req;
EnquiryRouter --> CloserFCL : Customer Enq;
EnquiryRouter --> RegionalMarketing : Customer Enq;
MuleESB --> SalesCloud : All Customer Data;
SalesCloud --> MarketingCloudDataExtensions : Customer Data & Preferences;
SalesCloud : Customer Data;
SalesCloud : Customer Preferences;
SalesCloud : Competition Entries;
OnlineBookings --> Starship : Customer Bookings;
Starship -> MuleESB: All Customer Data;
Starship : Booking Data;
PreferenceCenter --> MarketingCloudDataExtensions : Customer Data & Preference Updates;
LegacyPreferenceCenter --> MarketingCloudLists : Customer Data & Preference Updates;
MarketingCloudLists : Legacy Subscriptions;
MarketingCloudLists --> UnsubscribeFTP : Unsubscribes From Legacy Data;
MarketingCloudDataExtensions --> SalesCloud : Customer Data & Preference Updates;
MarketingCloudDataExtensions --> UnsubscribeFTP : Unsubscribe Email Replies;
MarketingCloudDataExtensions --> [*];
UnsubscribeFTP --> MuleESB : Process Unhandled Unsubscribes;
BrandWebsites --> BrochureExtract : Brochure Req;
BrochureExtract --> RegionalMarketing : Brochure Req;
AdhocCampaigns --> SalesCloud : Newsletter Subs, Competition Entries;
@enduml
)