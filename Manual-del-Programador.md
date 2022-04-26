<div align="justify">
 
<img src="https://user-images.githubusercontent.com/91060831/158379573-7c7fe284-87a3-40a3-b8eb-30874de5c57e.png" width="150"/>

El manual del programador, también conocido como Manual Técnico o del analista, juega un papel importante dentro del sistema debido a que luego de instalar el sistema y ponerlo en producción, se tiene la ardua tarea de darle mantenimiento para que el sistema continúe siendo operacional.

Tomando en cuenta que las personas que dan mantenimiento al sistema no necesariamente son las mismas personas que lo desarrollaron, es necesario contar con una herramienta o el manual técnico que me permita aprender fácilmente como está integrado el sistema desde el punto de vista técnico, presentando claramente cada uno de los procesos del sistemas y su interrelación para formar el sistema completo. Además de indicar cada uno de los datos o información que se almacena en la base de datos del sistema, sus relaciones y las transformaciones que sufren los datos para convertirse en información.

 

Elementos que debe incluir el Manual del Programador.

Al igual que el manual de usuario, el manual del Programador debe contener los elementos que sean los más importantes para la empresa. A continuación se proponen unas partes fundamentales para un manual del programador:

- Portada
- Índice
- Introducción
- Objetivos
- Requerimientos técnicos del sistema
- Diagrama Casos de Uso
- Diagrama de Clases
- Diagrama Entidad Relación y normalización de la base de datos
- Descripción de las tablas de la base de datos
- Definición y descripción de variables usadas en el sistema.
- Diccionario de datos
- La descripción de módulos o procesos detallando Entrada-Proceso-Salida.

## Diagrama de Casos de USO

<img src="https://raw.githubusercontent.com/alfonsogj14/ProyectoETS/develop/img/DiagramaCasosDeUso.jpg"/>

### Especificación Casos de USO

##### Autor: Farmacia


|  Actor | XXX (Nombre del Actor) |
|---|---|
| Descripción  | _Breve descripción del actor_  |
| Características  | _Características que describen al actor_ |
| Relaciones | _Relaciones que tiene con otros actores. Básicamente cuando realiza las mismas acciones que otro actor._  |
| Referencias | _Que casos de uso realiza_ |   
|  Notas |  _Notas adicionales_ |
| Autor  | _Quien desarrolla la especificación del actor_ |
|Fecha | _Fecha de la especificación_ |

__Casos de Uso autor Farmacia__

 |  Caso de Uso	CU | Registrarse  |
  |---|---|
  | Actor  |  Farmacia |
  | Descripción | La farmacia debe registrar su establecimiento con su horario |
  | Flujo básico | _Descripción paso a paso de la ejecución. (1->2->3.)_ |
  | Pre-condiciones | Debe solicitar Registrarse y a la comprobación del administrador  |  
  | Post-condiciones  | Podrá establecer un horario y contartar con los clientes a traves de la aplicación  |  
  |  Requerimientos | Farmacia Real  |
  |  Notas |  _Notas adicionales_ |
  | Autor  | Jefe de la Farmacia |
  |Fecha | Cuando se desee |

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

## Diagrama de Clases

<img src="https://raw.githubusercontent.com/alfonsogj14/ProyectoETS/main/img/DiagramaClasesPharmaGuardia.drawio.png"/>



### Elementos que debe incluir el manual del programador:

Estructura de datos y características físicas y lógicas de los archivos usados.
Detalle de las condiciones especiales de ejecución tales como banderas, palabras claves, prerrequisitos, usos específicos de recursos.
Descripción de interfaces con otros sistemas o aplicaciones.
Bitácora de cambios dentro de los mismos códigos fuentes que incluya el responsable del cambio, la fecha y la descripción del cambio

</div>