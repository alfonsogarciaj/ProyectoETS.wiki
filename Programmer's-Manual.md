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

<img src="https://raw.githubusercontent.com/alfonsogj14/ProyectoETS/develop/img/DiagramaCasosDeUso.jpg"/>

### Specification Use Cases

##### Author: Farmacia


| Actor | XXX (Actor's Name) |
|---|---|
Description | _Brief description of the actor_ | _Characteristics describing the actor_ | _Features describing the actor
Characteristics | _Characteristics that describe the actor_ | _Relationships with other actors_ | _Relationships that the actor has with other actors
| Relationships | Relationships that the actor has with other actors. Basically when it performs the same actions as another actor.
References _ _What use cases it performs_ | _Notes_ | _Additional notes_ | _Notes that describe the actor_ | _Note   
| Notes | _Additional notes_ |
| Author _ _Who developed the actor's specification_ | _Date_ _Date_ _Date of the actor's development_ | _Date of the actor's development
|Date _ _Date of specification_ | _Date of the specification_ |


Use Cases authored by Pharmacy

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


 |  Caso de Uso	CU | Identificarse  |
  |---|---|
  | Actor  |  Farmacia |
  | Descripción | La Farmacia debe identificarse para poder modificar o editar o contactar con los clientes |
  | Flujo básico | _Descripción paso a paso de la ejecución. (1->2->3.)_ |
  | Pre-condiciones | Debe estar registrado  |  
  | Post-condiciones  | Podrá editar su perfil  |  
  |  Requerimientos | Registrada  |
  |  Notas |  _Notas adicionales_ |
  | Autor  | Jefe de la Farmacia o cualquier empleado que se le permita|
  |Fecha | Cuando se desee |

##### Autor: Usuario/Cliente



|  Actor | XXX (Nombre del Actor) |
|---|---|
| Descripción  | _Breve descripción del actor_  |
| Características  | _Características que describen al actor_ |
| Relaciones | _Relaciones que tiene con otros actores. Básicamente cuando realiza las mismas acciones que otro actor._  |
| Referencias | _Que casos de uso realiza_ |   
|  Notas |  _Notas adicionales_ |
| Autor  | _Quien desarrolla la especificación del actor_ |
|Fecha | _Fecha de la especificación_ |

__Casos de Uso autor Usuario__

 |  Caso de Uso	CU | Registrarse  |
  |---|---|
  | Actor  |  Usuario/cliente |
  | Descripción | El cliente debe facilitar sus datos personales para su correcta creacion de perfil |
  | Flujo básico | _Descripción paso a paso de la ejecución. (1->2->3.)_ |
  | Pre-condiciones | Debe solicitar Registrarse  |  
  | Post-condiciones  | Podrá editar su perfil como también podrá establecer Farmacia de confianza para que el manejo de la aplicación sea mas comoda |  
  |  Requerimientos | Persona Física  |
  |  Notas |  _Notas adicionales_ |
  | Autor  | Cualquier Usuario |
  |Fecha | Cuando se desee |

 |  Caso de Uso	CU | Identificarse  |
  |---|---|
  | Actor  |  Usuario/cliente |
  | Descripción | El cliente debe facilitar sus datos personales |
  | Flujo básico | _Descripción paso a paso de la ejecución. (1->2->3.)_ |
  | Pre-condiciones | Debe estar Registrado  |  
  | Post-condiciones  | Podrá editar y contactar directamente con cualquier Farmacia |  
  |  Requerimientos | Persona Física  |
  |  Notas |  _Notas adicionales_ |
  | Autor  | Cualquier Usuario |
  |Fecha | Cuando se desee |

 |  Caso de Uso	CU | Añadir Farmacia  |
  |---|---|
  | Actor  |  Usuario/cliente |
  | Descripción | El cliente añadirá una farmacia de confianza que sera la que el suela ir |
  | Flujo básico | _Descripción paso a paso de la ejecución. (1->2->3.)_ |
  | Pre-condiciones | Debe estar identificado  |  
  | Post-condiciones  | Podrá contactar directamente con cualquier Farmacia |  
  |  Requerimientos | Persona Física  |
  |  Notas |  _Notas adicionales_ |
  | Autor  | Cualquier Usuario |
  |Fecha | Cuando se desee |

 |  Caso de Uso	CU | Eliminar Farmacia  |
  |---|---|
  | Actor  |  Usuario/cliente |
  | Descripción | El cliente eliminará una farmacia de confianza |
  | Flujo básico | _Descripción paso a paso de la ejecución. (1->2->3.)_ |
  | Pre-condiciones | Debe estar identificado  |  
  | Post-condiciones  | No le aparecerá mas como farmacia de confianza |  
  |  Requerimientos | Persona Física  |
  |  Notas |  _Notas adicionales_ |
  | Autor  | Cualquier Usuario |
  |Fecha | Cuando se desee |

 |  Caso de Uso	CU | Modificar Farmacia  |
  |---|---|
  | Actor  |  Usuario/cliente |
  | Descripción | El cliente modificara una farmacia de confianza que sera la que el suela ir |
  | Flujo básico | _Descripción paso a paso de la ejecución. (1->2->3.)_ |
  | Pre-condiciones | Debe estar identificado  |  
  | Post-condiciones  | Podrá contactar directamente con cualquier Farmacia |  
  |  Requerimientos | Persona Física  |
  |  Notas |  _Notas adicionales_ |
  | Autor  | Cualquier Usuario |
  |Fecha | Cuando se desee |

 |  Caso de Uso	CU | Buscar Farmacia  |
  |---|---|
  | Actor  |  Usuario/cliente |
  | Descripción | El cliente podrá buscar la farmacia de guardia |
  | Flujo básico | _Descripción paso a paso de la ejecución. (1->2->3.)_ |
  | Pre-condiciones | No es necesario estar Registrado ni Identificado, solo podrá ver que Farmacias estan de Guardia  |  
  | Post-condiciones  | Podrá ver por diferentes formas cual es la Farmacia de guardia que mejor le venga |  
  |  Requerimientos | Persona Física  |
  |  Notas |  _Notas adicionales_ |
  | Autor  | Cualquier Usuario |
  |Fecha | Cuando se desee |

### Diagrama de Clases

<img src="https://raw.githubusercontent.com/alfonsogj14/ProyectoETS/main/img/DiagramaClasesPharmaGuardia.drawio.png"/>


### Diagrama Entidad Relación y normalización de la base de datos

- [ ] In process

### Descripción de las tablas de la base de datos

- [ ] In process

### Definición y descripción de variables usadas en el sistema.

- [ ] In process

### Diccionario de datos

- [ ] In process

### La descripción de módulos o procesos detallando Entrada-Proceso-Salida.

- [ ] In process

### Elementos que debe incluir el manual del programador:

Estructura de datos y características físicas y lógicas de los archivos usados.
Detalle de las condiciones especiales de ejecución tales como banderas, palabras claves, prerrequisitos, usos específicos de recursos.
Descripción de interfaces con otros sistemas o aplicaciones.
Bitácora de cambios dentro de los mismos códigos fuentes que incluya el responsable del cambio, la fecha y la descripción del cambio

</div>