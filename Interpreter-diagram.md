
![Customer Interaction Interpreter](http://g.gravizo.com/svg?
@startuml;
(*) --> CustomerInteraction;
if "Matching correlation id exists" then;
  -->[true] "Some Activity";
else;
  -->[false] "Something Else";
endif;
@enduml;
)