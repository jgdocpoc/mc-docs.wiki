
![Create Competition Entry](http://g.gravizo.com/svg?
@startuml
[*] --> BrandWebsites;
state BrandWebsites {;
  EnquiryForm --> EnquiryRouter;
  CompetitionEntryForm --> EnquiryRouter;
  NewsletterSubscription --> EnquiryRouter;
  BrochureRequest --> EnquiryRouter;
EnquiryRouter --> ActiveMQ;
};
state AdHocCampaigns {;
  OffsiteDataEntry --> CSVFile;
};
state SalesforceImportTools {;
 CSVFile --> MapToCustomerInteraction : Prepare Data Loader insert;
};
state ActiveMQ {;
};
state MuleESB {;
  ActiveMQ -> WebInteraction;
  WebInteraction -> CanonicalContact;
  CanonicalContact -> SFCustomerInteraction;
};
state SalesForce {;
  MapToCustomerInteraction --> CustomerInteractionEntity : Upload to an intermediate entity;
  SFCustomerInteraction --> CustomerInteractionEntity : Write to salesforce via standard api;
  CustomerInteractionEntity--> Contact;  
  CustomerInteractionEntity--> CampaignEntry;
};
@enduml
)
