
![Create Competition Entry](http://g.gravizo.com/svg?
@startuml
[*] --> BrandWebsites;
state BrandWebsites {;
  EnquiryForm --> EnquiryRouter;
  CompetitionEntryForm --> EnquiryRouter;
  NewsletterSubscription --> EnquiryRouter;
  BrochureRequest --> EnquiryRouter;
};
state AdHocCampaigns {;
  OffsiteDataEntry --> CSVFile;
};
state SalesforceImportTools {;
 CSVFile --> MapToCustomerInteraction : Prepare Data Loader insert;
};
state MuleESB {;
  EnquiryRouter --> ActiveMQ;
  ActiveMQ -> CanonicalDataModel : Transform to CDM Contact;
  CanonicalDataModel -> CustomerInteractionEntity;
};
state SalesForce {;
  MapToCustomerInteraction --> CustomerInteractionEntity : Upload to an intermediate entity;
  CustomerInteraction --> CustomerInteractionEntity : Write to salesforce via standard api;
  CustomerInteractionEntity--> Contact;  
  CustomerInteractionEntity--> CampaignEntry;
};
@enduml
)
