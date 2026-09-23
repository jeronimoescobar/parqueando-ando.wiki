## Product Vision Board

<img width="1024" height="768" alt="Gráfica Ventajas Inconvenientes Cuadro Comparativo Esquema Ideas Doodle Colorido" src="https://github.com/user-attachments/assets/2bab0363-4975-48be-ac89-3080cb05e4c0" />

## Requirements Prioritisation (MoSCoW)


**1. User registration (C)**

The Parqueando Ando system COULD allow users to create an account by providing the required registration information.


**2. User login (C)**

The Parqueando Ando system COULD allow registered users to log in using their credentials.


**3. User profile (C)**

The Parqueando Ando system COULD allow registered users to view and update their profile information.


**4. Parking lot list (M)**

The Parqueando Ando system MUST display a list of all available EAFIT parking lots.


**5. Real-time parking availability (M)**

The Parqueando Ando system MUST provide users with real-time information about parking availability at each parking lot.


**6. Available parking spaces (M)**

The Parqueando Ando system MUST display the number of available parking spaces for each parking lot.


**7. Parking occupancy status (M)**

The Parqueando Ando system MUST display the occupancy status of each parking lot based on its current availability.


**8. Parking lot map (M)**

The Parqueando Ando system MUST display the location of each parking lot on a map.


**9. Recommended parking lot (S)**

The Parqueando Ando system SHOULD recommend a parking lot based on current parking availability.


**10. Estimated waiting time (M)**

The Parqueando Ando system MUST display the estimated waiting time for each parking lot.


**11. Search parking lots (S)**

The Parqueando Ando system SHOULD allow users to search for parking lots by name.


**12. Filter parking lots (S)**

The Parqueando Ando system SHOULD allow users to filter parking lots based on their availability.


**13. Parking availability history (C)**

The Parqueando Ando system COULD provide users with historical parking availability information.


**14. Notifications and alerts (C)**

The Parqueando Ando system COULD notify users when the availability status of a selected parking lot changes.


**15. Context-aware interface adaptation (C)**

The Parqueando Ando system COULD adapt its interface and interaction elements to different screen sizes and devices, ensuring that users can easily access parking availability, navigation, and parking-related information without loss of usability or functionality.


**16. Administrator dashboard (S)**

The Parqueando Ando system SHOULD provide administrators with a dashboard to monitor parking information.


**17. Parking data management (S)**

The Parqueando Ando system SHOULD allow administrators to manage parking lot information.


**18. Reports and statistics (C)**

The Parqueando Ando system COULD generate reports and statistics about parking lot occupancy.


**19. REST API integration (C)**

The Parqueando Ando system COULD integrate with a REST API to obtain parking availability data.


**20. Secure user authentication (C)**

The Parqueando Ando system COULD authenticate registered users securely before providing access to protected features.

**21. External transportation links (S) - New requirement**

The Parqueando Ando system SHOULD provide quick access links to external transportation services, allowing users to open platforms such as Uber, DiDi, or InDrive whenever the user requires or wishes to use them.

## Requirements Specification (Using template)

| ID | Functional Requirement |
|----|-------------------------|
| FR1 | The Parqueando Ando system could provide users with the ability to create an account by submitting the required registration information. |
| FR2 | The Parqueando Ando system could provide registered users with the ability to log in using their credentials. |
| FR3 | If a user is logged in, then the Parqueando Ando system should provide the user with the ability to view their profile information. |
| FR4 | If a user is logged in, then the Parqueando Ando system should provide the user with the ability to update their profile information. |
| FR5 | The Parqueando Ando system shall display all university parking lots. |
| FR6 | The Parqueando Ando system shall display the reported occupancy status (available, limited, or full) for each parking lot, including an explicit message when full. |
| FR7 | The Parqueando Ando system should display an estimated occupancy level for each parking lot instead of an exact count. |
| FR8 | The Parqueando Ando system could display the location of each parking lot on a map. |
| FR9 | The Parqueando Ando system could recommend a parking lot based on its current availability. |
| FR10 | The Parqueando Ando system should provide users with the ability to search for a parking lot by name. |
| FR11 | The Parqueando Ando system should provide users with the ability to filter parking lots based on their availability. |
| FR12 | The Parqueando Ando system could display the historical parking availability information for each parking lot. |
| FR13 | If the status of a selected parking lot changes, then the Parqueando Ando system could notify the user. |
| FR14 | If an administrator is logged in, then the Parqueando Ando system should provide the administrator with a monitoring dashboard. |
| FR15 | If an administrator is logged in, then the Parqueando Ando system shall provide the administrator with the ability to manage parking lot information. |
| FR16 | The Parqueando Ando system could generate reports and statistics about parking lot occupancy. |
| FR17 | The Parqueando Ando system should allow a user to report that a parking spot has become available. |
| FR18 | The Parqueando Ando system should allow a user to report that a parking spot has been occupied. |
| FR19 | The Parqueando Ando system could allow users to mark favorite parking zones. |
| FR20 | The Parqueando Ando system shall display the date and time of the last report for each parking lot. |
| FR21 | The Parqueando Ando system should allow users to manually refresh availability information. |
| FR22 | The Parqueando Ando system should display the estimated total capacity of each parking lot. |
| FR23 | The Parqueando Ando system should allow users to view detailed information about a selected parking lot. |
| FR24 | The Parqueando Ando system could display the rules and restrictions for each parking lot. |
| FR25 | The Parqueando Ando system could allow users to report incorrect information regarding a parking lot. |
| FR26 | The Parqueando Ando system shall store the history of user-submitted reports. |
| FR27 | The Parqueando Ando system should provide an administrator with the ability to delete invalid reports. |
| FR28 | The Parqueando Ando system could display occupancy statistics for a specific parking lot. |
| FR29 | The Parqueando Ando system shall validate report information before updating a parking lot status. |
| FR30 | The Parqueando Ando system could display general information about university parking facilities. |
| FR31 | The Parqueando Ando system could allow users to contact the administrator through the web application. |
| FR32 | The Parqueando Ando system shall display the available space types for each parking lot (car, motorcycle, accessibility). |
| FR33 | The Parqueando Ando system should allow users to report availability for a specific space type within a parking lot. |
| FR34 | The Parqueando Ando system should display a graphical indicator of the estimated occupancy level for each parking lot. |
| FR35 | The Parqueando Ando system should allow users to filter parking lots by space type. |
| FR36 | If an administrator is logged in, then the Parqueando Ando system shall allow the administrator to configure the available space types for a parking lot. |
| FR37 | (NEW) The Parqueando Ando system should provide users with quick links to external transportation services, enabling them to access third-party platforms such as Uber, DiDi, or InDrive whenever they require or wish to use them. |

## Pitch - Draft Version

Encontrar un parqueadero dentro de un campus universitario puede convertirse en una experiencia frustrante. En EAFIT, especialmente en horas pico, muchos estudiantes, visitantes y empleados llegan en vehículo sin saber si encontrarán cupo, cuánto tardarán en ingresar o cuál zona de parqueo les conviene más. Esto genera filas, recorridos innecesarios, congestión y, en algunos casos, retrasos para clases, reuniones o actividades importantes.

Para responder a esta necesidad nace Parqueando Ando, una aplicación web desarrollada por Alejandro Cifuentes, David Zapata, Nicolás Moreno y Jerónimo Escobar. Nuestra propuesta busca centralizar la información de los parqueaderos del campus para que los usuarios puedan tomar decisiones antes de ingresar a la universidad.

En esta fase de entrega, la aplicación permite visualizar todos los parqueaderos disponibles en el campus y consultar su ubicación por medio de un mapa. Para cada parqueadero, se muestra el estado de ocupación reportado como disponible, limitado o lleno, junto con un mensaje explícito cuando ya no hay espacios disponibles. También presenta el número de cupos por tipo de vehículo, incluyendo carros, motos y espacios para personas con movilidad reducida.

Adicionalmente, Parqueando Ando muestra un tiempo estimado de espera para cada zona de parqueo. Esto ayuda a que el usuario evalúe si conviene dirigirse a un parqueadero específico o buscar otra alternativa. La aplicación también puede recomendar un parqueadero según su disponibilidad actual y ofrece enlaces rápidos a servicios de transporte externo y carpooling, como Uber, DiDi, InDrive o alternativas de viaje compartido, cuando estacionar no sea una opción conveniente.

Aunque el proyecto está diseñado inicialmente para EAFIT, esta solución puede adaptarse a otras universidades que enfrentan problemas similares de movilidad y alta demanda de estacionamiento. Al ofrecer información centralizada y actualizada, se reducen los recorridos innecesarios, las filas, la congestión y el estrés asociado a buscar parqueadero.

Con Parqueando Ando, buscamos transformar un proceso incierto y repetitivo en una experiencia rápida, informada y eficiente, aprovechando mejor la infraestructura existente y contribuyendo a una movilidad universitaria más inteligente.

## Component Diagram (Sprint 3)

<img width="1241" height="1268" alt="image" src="https://github.com/user-attachments/assets/d811204a-474d-47f2-bbcd-a0a999fc1368" />


## data Model (Sprint 3)

<img width="1024" height="388" alt="image" src="https://github.com/user-attachments/assets/88ff5fbc-d154-4ee1-b821-767cb2210d0b" />



## Deployment Diagram (Sprint 3)

<img width="1533" height="721" alt="image" src="https://github.com/user-attachments/assets/9c7ca892-d019-4d54-9d39-a6d94ec73d8c" />


## Brand Identity
### logo (Option 1)
<img width="512" height="512" alt="image" src="https://github.com/user-attachments/assets/06ff9ece-8c39-4639-84b5-fa6c72ef085d" />

### Slogan (Option 1)
Find your space, in real time.

### Color palette (Option 1)

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/0730d6e5-6213-4bcf-a924-b4d83506e058" />

### Logo, Slogan, Color palette (Option 2)
<img width="1408" height="768" alt="Gemini_Generated_Image_5bkdvn5bkdvn5bkd" src="https://github.com/user-attachments/assets/223209fa-6523-4ed2-a65a-8b82c855f15e" />
<img width="1408" height="768" alt="Gemini_Generated_Image_tftebctftebctfte" src="https://github.com/user-attachments/assets/121b0bb1-6be0-4d02-97f0-3c4db4b8dca5" />

## Usability Evaluation 
https://docs.google.com/spreadsheets/d/10ppUsyIvrRmRHzIldaF3vNowpyWOn4pb/edit?usp=sharing&ouid=107892422022941899746&rtpof=true&sd=true