There are several types of interactions with current and potential customers that do not result in a booking but should result in a record of that person's details being created, and also the details of their interaction where appropriate.  The focus for this project is on interactions that take place through the brand websites, or are recorded in an ad-hoc fashion by third parties and are manually uploaded.

These interactions can include:
* Filling out an enquiry form
* Requesting a brochure
* Adding trips to a shortlist
* Entering a competition
* Subscribing for a newsletter - this can take place as a discrete action, or by checking an opt-in option during any of the previous activities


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
