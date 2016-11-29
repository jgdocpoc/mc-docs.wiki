
![Alt text](http://g.gravizo.com/svg?
@startuml;
boundary ContactUpsert;
participant BrandWebsites;
participant EnquiryRouter;
participant MuleESB;
participant SalesCloud;
participant DupeBlocker;
participant MarketingCloud;
WebsiteCustomer -> BrandWebsites: Subscribe to newsletter;
BrandWebsites -> EnquiryRouter: Retrieve new subscriptions;
EnquiryRouter -> MuleESB: Transform and push;
MuleESB -> SalesCloud: Transform and push;
SalesCloud -> DupeBlocker: Match customers;
activate DupeBlocker;
DupeBlocker -> SalesCloud: Merge customers;
destroy DupeBlocker;
SalesCloud -> MarketingCloud: Update MarketingCloud;
MarketingCloud -> WebsiteCustomer: Send newsletters;
@enduml
)
