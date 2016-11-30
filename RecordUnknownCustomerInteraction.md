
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
  CSVFile --> SalesforceImportTools : Manual Mapping;
};
state SalesforceImportTools {;
};
state ActiveMQ {;
};
state MuleESB {;
  ActiveMQ -> WebInteraction;
  WebInteraction -> CanonicalContact;
  CanonicalContact -> SFCustomerInteraction;
};
state SalesForce {;
  SalesforceImportTools --> CustomerInteractionEntity : Manual Upload;
  SFCustomerInteraction --> CustomerInteractionEntity : Standard API;
  CustomerInteractionEntity--> Contact;  
  CustomerInteractionEntity--> CampaignEntry;
  CustomerInteractionEntity--> Order;
  CustomerInteractionEntity--> Activity;
};
@enduml
)
