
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
    WebInteraction : json;
  CanonicalContact -> SFCustomerInteraction;
    CanonicalContact : xml;
};
state SalesForce {;
  SalesforceImportTools --> CustomerInteraction : Manual Upload;
  SFCustomerInteraction --> CustomerInteraction : Standard API;
  CustomerInteraction --> Contact;  
  CustomerInteraction --> CampaignEntry;
  CustomerInteraction --> Order;
  CustomerInteraction --> Activity;
};
@enduml
)
