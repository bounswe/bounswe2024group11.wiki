## Basics

Use case diagrams are a type of behavioral diagram used in the Unified Modeling Language (UML) to visualize the functional requirements of a system, including the interactions between users (or "actors") and the system itself, to achieve a goal. These diagrams provide a high-level view of a system and are instrumental in capturing the dynamic aspects of software systems. They help stakeholders understand the system's functionality and serve as a guide for the development process.

Use case diagrams serve several purposes in software development:

- **Requirements Gathering:** They help in identifying and organizing system requirements by visualizing the functionalities the system needs to provide to users.

- **System Design:** These diagrams assist in the design phase by offering a clear picture of the system's intended functionality and interaction with users.

- **Stakeholder Communication:** Use case diagrams are easily understandable by non-technical stakeholders, facilitating effective communication about system functionality and requirements.

- **Planning and Estimation:** They can be used to identify the scope of work for project planning and estimation.

## Examples

#### Log in 
```
@startuml
title Social Media App Login Flow

start
:Start App;

:Enter Credentials;
note right: User types in\nusername and password

if (Credentials Correct?) then (yes)
  :Access Granted;
  :Navigate to Home Screen;
else (no)
  :Display Error Message;
endif
stop
@enduml
```


#### Post a message with photo

```
@startuml
!theme plain

title Post Message with Photo Upload Flow

start
:Open Post Creator;

:Enter Message;
note right: User types in\ntheir message

:Select "Add Photo";
:Choose Photo from Device;
note right: User selects a\nphoto to upload

if (Photo Valid?) then (yes)
  :Upload Photo;
  note right: Photo is uploaded\nto the server

    :Preview Post;
    if (Confirm Post?) then (yes)
      :Post Message\nwith Photo;
      note right: Message and photo\nare published
    else (no)
      -[hidden]-> (Enter Message);
    endif
 
else (no)
  :Display Error Message;
  note right: "Invalid photo format\nor size"
  :Prompt to Choose Again;
  -[hidden]-> ;
endif

stop
@enduml

```

## Links

- [PlantUML](https://plantuml.com/) 
- [Mermaid](https://mermaid.js.org/) 
- [draw.io](https://app.diagrams.net/)
- [Lucidchart](https://www.lucidchart.com/pages/)
