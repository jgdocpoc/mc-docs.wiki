
![Customer Interaction Interpreter](http://g.gravizo.com/svg?
@startuml;
(*) --> CustomerInteraction;
if "Matching correlation id exists" then;
  -left-> [true] "Look for contact ID in matching records";
  if "Matching records have contact ID" then;
    -->[true] "Get contact ID";
    --> "Resolve contact ID if merged";
  else;
    -right->[false] "Create contact";
  endif;
else;
  -->[false] "Create contact";
endif;
"Create contact" --> "Create interaction objects";
"Resolve contact ID if merged" --> "Create interaction objects";
@enduml;
)