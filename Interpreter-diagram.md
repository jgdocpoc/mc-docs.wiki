![Customer Interaction Interpreter Jan 2017](http://g.gravizo.com/svg?
@startuml;
(*) --> "CustomerInteraction object created";
--> "Create contact";
--> "Create interaction objects";
@enduml;
)


![Customer Interaction Interpreter End State](http://g.gravizo.com/svg?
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