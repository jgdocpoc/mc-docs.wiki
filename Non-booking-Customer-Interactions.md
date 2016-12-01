## Will be Jan 2017

![Create Competition Entry](http://g.gravizo.com/svg?
@startuml
[*] --> BrandWebsites;
state BrandWebsites {;
  EnquiryForm --> EnquiryRouter;
  CompetitionEntryForm --> EnquiryRouter;
  NewsletterSubscription --> EnquiryRouter;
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
  WebInteraction -> CanonicalContact : Transform;
    WebInteraction : json;
  CanonicalContact -> SalesForceCustomerInteraction : Transform;
};
state SalesForce {;
  SalesforceImportTools --> CustomerInteraction : Manual Upload;
  SalesForceCustomerInteraction --> CustomerInteraction : Standard API;
  CustomerInteraction --> Contact;  
  CustomerInteraction --> CampaignEntry;
};
@enduml
)

## End state

![Create Competition Entry](http://g.gravizo.com/svg?
@startuml
[*] --> BrandWebsites;
state BrandWebsites {;
  EnquiryForm --> EnquiryRouter;
  CompetitionEntryForm --> EnquiryRouter;
  NewsletterSubscription --> EnquiryRouter;
  BrochureRequest --> EnquiryRouter;
  ShortList --> EnquiryRouter;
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
  WebInteraction -> CanonicalContact : Transform;
    WebInteraction : json;
  CanonicalContact -> SalesForceCustomerInteraction : Transform;
};
state SalesForce {;
  SalesforceImportTools --> CustomerInteraction : Manual Upload;
  SalesForceCustomerInteraction --> CustomerInteraction : Standard API;
  CustomerInteraction --> Contact;  
  CustomerInteraction --> CampaignEntry;
  CustomerInteraction --> Order;
  CustomerInteraction --> Activity;
};
@enduml
)
