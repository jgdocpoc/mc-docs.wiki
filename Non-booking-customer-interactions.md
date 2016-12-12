There are several types of interactions with current and potential customers that do not result in a booking but should result in a record of that person's details being recorded, and also the details of their interaction where appropriate.  The focus for this project is on interactions that take place through the brand websites, or are recorded in an ad-hoc fashion by third parties and are manually uploaded.

These interactions can include:
* Filling out an enquiry form
* Requesting a brochure
* Adding trips to a shortlist
* Entering a competition
* Subscribing for a newsletter - this can take place as a discrete action, or by checking an opt-in option during any of the previous activities

It is not currently possible to positively identify the customer as an existing contact at the point of interaction, so all interactions will result in a new contact being created.  Downstream de-duplication processes will merge the new contact and their interaction with an existing contact where appropriate.  The contact merge process is covered here: [Sales Cloud contact merge](https://github.com/peak-adventure-travel/marketing-cloud-documentation/wiki/Sales-Cloud-contact-merge)

## Jan 2017

The initial focus is on capturing:
* Subscriptions from several different sources
* Manual uploads of competition entries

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
  CanonicalContact -> SalesForceContact : Transform;
};
state SalesForce {;
  SalesforceImportTools --> CustomerInteraction : Manual Upload;
  SalesForceContact --> Contact : Standard API;  
  CustomerInteraction --> Contact;  
  CustomerInteraction --> CampaignEntry;
    CustomerInteraction : trigger decomposes and replicates transient entity;
};
@enduml
)

## Phase 2

Phase 2 adds:
* Fully integrated competition entries from brand websites
* The capability to capture other interactions both from brand websites and manual uploads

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
    CustomerInteraction : trigger decomposes and replicates transient entity;
};
@enduml
)

## End state

The final state differs from the initial state in two significant ways:
* The capture of more types of interactions is possible
* Multiple interactions should be captured as a unit.  This is achieved by the logic encapsulated in the "CustomerInteractionIntrepreter" represented on this diagram.  The details of the CustomerInteractionInterpreter are described below.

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
  CustomerInteraction --> CustomerInteractionInterpreter;  
    CustomerInteractionInterpreter : trigger decomposes and replicates transient entity;
  CustomerInteractionInterpreter --> Contact;  
  CustomerInteractionInterpreter --> CampaignMember;
  CustomerInteractionInterpreter --> Order;
  CustomerInteractionInterpreter --> Activity;
};
@enduml
)

## Customer Interaction Interpreter
The CustomerInteraction object is a transient object whose only purpose is to allow a single point of entry for manual uploads.  On creation of a CustomerInteraction object, a trigger fires which will interpret and decompose the newly created object, creating a new Contact object if necessary, and other objects to represent the interaction, for example, CampaignMember, Order and associated OrderItem, ActivityHistory, products added to a shortlist and so on.

It is important that several of these items can be submitted as a unit and only one contact is created.  This will be achieved by the submitting system providing a correlation identifier to unify the various interactions as belonging to one contact.

### Jan 2017

The initial does not support saving several interactions as a unit.  This is unnecessary as the primary goal here is to support manual uploads which will not contain multiple interactions for the one contact.

![Customer Interaction Interpreter Jan 2017](http://g.gravizo.com/svg?
@startuml;
(*) --> "CustomerInteraction object created";
--> "Create contact";
--> "Create interaction objects";
@enduml;
)

### End state

The desired end state uses an externally created correlation ID to unify interactions under the one contact.

![Customer Interaction Interpreter](http://g.gravizo.com/svg?
@startuml;
(*) --> "CustomerInteraction object created";
--> "Search for correlation id in existing records";
if "Matching correlation id exists" then;
  -right-> [true] "Look for contact ID in matching records";
  if "Contact ID found" then;
    -->[true] "Resolve contact ID if merged";
  else;
    -left->[false] "Create contact";
  endif;
else;
  -->[false] "Create contact";
endif;
"Create contact" --> "Create interaction objects";
"Resolve contact ID if merged" --> "Create interaction objects";
@enduml;
)