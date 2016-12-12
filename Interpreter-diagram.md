
![Customer Interaction Interpreter](http://g.gravizo.com/svg?
@startuml;
(*) --> CustomerInteraction;
if "Matching correlation id exists" then;
  if "Matching records have contact ID" then;
    -->[true] "Get contact ID";
  else;
    -->[false] "Create contact";
  endif;
else;
  -->[false] "Create contact";
endif;
"Create contact" --> "Create interaction objects";
"Get contact ID" --> "Create interaction objects";
@enduml;
)