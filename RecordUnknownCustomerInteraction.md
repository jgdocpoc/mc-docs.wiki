
![Create Competition Entry](http://g.gravizo.com/svg?
@startuml
[*] --> BrandWebsites;
state BrandWebsites {;
  CompetitionEntryForm --> EnquiryRouter : Pick up new entries;
};
state AdHocCampaigns {;
  OffsiteCompetitionEntry --> CampaignCSVFile : Enter competition offsite;
};
state SalesforceDataLoader {;
 CampaignCSVFile --> MapToSFCompetitionEntry : Prepare Data Loader insert;
};
state MuleESB {;
  EnquiryRouter --> ActiveMQ;
  ActiveMQ -> CanonicalDataModel : Transform to CDM Contact;
CanonicalDataModel -> SalesforceCompetitionEntry : Transform to SF competition entry;
};
state SalesForce {;
  MapToSFCompetitionEntry --> CompetitionEntryEntity : Upload to an intermediate entity;
  CompetitionEntryEntity --> Contact;  
  CompetitionEntryEntity --> CampaignEntry;
  SalesforceCompetitionEntry --> CompetitionEntryEntity : Write to salesforce via standard api;
};
@enduml
)
