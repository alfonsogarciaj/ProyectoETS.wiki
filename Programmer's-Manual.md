<div align="justify">
 
<img src="https://user-images.githubusercontent.com/91060831/158379573-7c7fe284-87a3-40a3-b8eb-30874de5c57e.png" width="150"/>

The programmer's manual, also known as the Technical or Analyst Manual, plays an important role within the system because after installing the system and putting it into production, there is the arduous task of maintaining it so that the system continues to be operational.

Taking into account that the people who maintain the system are not necessarily the same people who developed it, it is necessary to have a tool or technical manual that allows me to easily learn how the system is integrated from a technical point of view, clearly presenting each of the system processes and their interrelation to form the complete system. In addition to indicating each of the data or information that is stored in the system's database, their relationships and the transformations that the data undergoes to become information.

### Introduction

- [ ] In process

### Objectives

- [ ] In process

### Technical system requirements

- [ ] In process

### Use Case Diagram

<img src="https://user-images.githubusercontent.com/91060831/165343209-a381001f-f208-4d66-94b0-8bc26009d6c6.png"/>

### Specification Use Cases

##### Author: Farmacia


| Actor | XXX (Actor's Name) |
|---|---|
Description | _Brief description of the actor_ | _Characteristics describing the actor_ | _Features describing the actor
Characteristics | _Characteristics that describe the actor_ | _Relationships with other actors_ | _Relationships that the actor has with other actors
| Relationships | Relationships that the actor has with other actors. Basically when it performs the same actions as another actor.
References _ _What use cases it performs_ | _Notes_ | _Additional notes_ | _Notes that describe the actor_ | _Note   
| Notes | _Additional notes_ |
| Author: Who developed the actor's specification_ | _Date_ _Date_ _Date of the actor's development_ | _Date of the actor's development
|Date: Date of specification_ | _Date of the specification_ |


__Use Cases authored by Pharmacy__

 | CU Use Case | Register |
  |---|---|
  | Actor | Pharmacy |
  | Description | The pharmacy must register its establishment with its schedule.
  | Basic flow | _Step by step description of the execution. (1->2->3.)_ |
  | Pre-conditions | Must apply for registration and administrator verification | Post-conditions | Post-conditions | Post-conditions | Post-conditions | Post-conditions | Post-conditions  
  | Post-conditions | You will be able to set up a schedule and contact customers through the application.  
  | Requirements | Real Pharmacy |
  | Notes | Additional Notes |
  | Author | Chief Pharmacist |
  Date | | When desired |


 | CU Use Case | Identify |
  |---|---|
  | Actor | Pharmacy |
  | Description | The Pharmacy must identify itself in order to be able to modify or edit or contact customers.
  | Basic flow | _Step by step description of the execution. (1->2->3.)_ |
  | Pre-conditions | Must be registered | Post-conditions | Post-conditions | Post-conditions | Post-conditions | Post-conditions  
  | | Post-conditions | You will be able to edit your profile |  
  | | Requirements | Registered |
  | _Additional Notes | _Additional Notes_ |
  | Author | Head of Pharmacy or any employee who is allowed to do so| | Date | When you wish to edit your profile | | Date | When you wish to edit your profile | | Date |
  | | Date | When desired |

##### Author: User/Customer



| Actor | XXX (Actor's Name) |
|---|---|
Description | _Brief description of the actor_ | _Characteristics describing the actor_ | _Features describing the actor
Characteristics | _Characteristics that describe the actor_ | _Relationships with other actors_ | _Relationships that the actor has with other actors
| Relationships | _Relationships that the actor has with other actors. Basically when it performs the same actions as another actor.
References _ _What use cases it performs_ | _Notes_ | _Additional notes_ | _Notes that describe the actor_ | _Note   
| Notes | _Additional notes_ |
| Author _ _Who developed the actor's specification_ | _Date_ _Date_ _Date of the actor's development_ | _Date of the actor's development
|Date _ _Date of specification_ | _Date of the specification_ |

__User Author Use Cases__

 CU Use Case | | Register |
  |---|---|
  | Actor | User/Customer |
  | Description: The customer must provide his personal data for the correct creation of the profile.
  | Basic flow | _Step by step description of the execution. (1->2->3.)_ |
  Pre-conditions | You must apply for registration | Post-conditions | Post-conditions | Post-conditions | Post-conditions | Post-conditions  
  | Post-conditions | You will be able to edit your profile as well as set up a trusted pharmacy to make the application more user friendly.  
  | | Requirements | Physical Person |
  | Notes | _Additional Notes |
  | Author | Any User |
  Date | | When desired |

 | CU Use Case | Identify |
  |---|---|
  | Actor | User/Customer |
  Description | Customer must provide his personal data | _Basic flow | _Step-by-step description of the execution | _Step-by-step description of the execution.
  | Basic flow | _Step-by-step description of the execution. (1->2->3.)_ |
  | Pre-conditions | Must be Registered |  
  | | Post-conditions | Must be able to edit and contact directly with any Pharmacy | | | Requirements | Person with the right to edit and contact directly with any Pharmacy |  
  | | Requirements | Natural Person |
  | Notes | _Additional Notes |
  | Author | Any User |
  | | Any User | | Date | Any Time |

 CU Use Case | Add Pharmacy | Add Pharmacy |
  |---|---|
  | Actor | User/Customer |
  | Description: The customer will add a trusted pharmacy which will be the one he usually goes to.
  | Basic flow | _Step by step description of the execution. (1->2->3.)_ |
  Pre-conditions | Must be identified | Post-conditions | Post-conditions | Post-conditions | Post-conditions | Post-conditions  
  | | Post-conditions | You will be able to contact any Pharmacy directly.  
  | Requirements | Physical Person |
  | Notes | _Additional Notes |
  | Author | Any User |
  | | Any User | | Date | When desired |

 Use Case CU | | Delete Pharmacy | |
  |---|---|
  | Actor | User/Customer |
  | Description: The customer will delete a trusted pharmacy.
  | Basic flow | _Step by step description of the execution. (1->2->3.)_ |
  Pre-conditions | Must be identified | Post-conditions | Must be identified |  
  | | Post-conditions | You will no longer be listed as a trusted pharmacy.  
  | Requirements | Physical Person |
  | Notes | _Additional Notes |
  | Author | Any User |
  Date | Any User | Any Time |

 | CU Use Case | Modify Pharmacy |
  |---|---|
  | Actor | User/Customer |
  | Description: The customer will modify a trusted pharmacy which is the one he usually goes to.
  | Basic flow | _Step by step description of the execution. (1->2->3.)_ |
  Pre-conditions | Must be identified | Post-conditions | Post-conditions | Post-conditions | Post-conditions | Post-conditions  
  | | Post-conditions | You will be able to contact any Pharmacy directly |  
  | Requirements | Physical Person |
  | Notes | _Additional Notes |
  | Author | Any User |
  | | Any User | | Date | When desired |

 | CU Use Case | Search Pharmacy |
  |---|---|
  | Actor | User/Customer |
  | Description: The customer will be able to search for the on-call pharmacy.
  | Basic flow | _Step by step description of the execution. (1->2->3.)_ |
  | Pre-conditions | It is not necessary to be Registered or Identified, you can only see which Pharmacies are on duty.  
  | Post-conditions | You will be able to see by different ways which is the Pharmacy on duty that best suits your needs.  
  Requirements | Requirements | Physical Person |
  | Notes | _Additional Notes |
  | Author | Any User |
  | | Date | Any User |

### Class Diagram

<img src="https://raw.githubusercontent.com/alfonsogj14/ProyectoETS/main/img/DiagramaClasesPharmaGuardia.drawio.png"/>


### Entity-Relationship Diagram and database normalization

- [ ] In process

### Description of the database tables

- [ ] In process

### Definition and description of variables used in the system.

- [ ] In process

### Data dictionary

- [ ] In process

### The description of modules or processes detailing Input-Process-Output.

- [ ] In process

### Elements to be included in the programmer's manual:

Data structure and physical and logical characteristics of the files used.
Details of special execution conditions such as flags, keywords, prerequisites, specific uses of resources.
Description of interfaces with other systems or applications.
Change log within the source code itself, including the person responsible for the change, the date and description of the change.

</div>