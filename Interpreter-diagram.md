
![Customer Interaction Interpreter](http://g.gravizo.com/svg?
@startuml;
(*) --> CustomerInteraction;
if "Matching correlation id exists" then;
  if "Matching records have contact ID" then;
    -->[true] "Do something";
  else;
    -->[false] "Create contact";
  endif;
else;
  -->[false] "Create contact";
endif;
@enduml;
)