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


**15. Responsive web interface (C)**

The Parqueando Ando system COULD provide a responsive web interface that adapts to different screen sizes.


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

The Parqueando Ando system SHOULD provide quick access links to external transportation and carpooling services, allowing users to open platforms such as Uber, DiDi, InDrive, or carpoolservices when parking is unavailable.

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
| FR37 | (NEW) The Parqueando Ando system SHOULD provide quick access links to external transportation and carpooling services, allowing users to open platforms such as Uber, DiDi, InDrive, or carpoolservices when parking is unavailable. |

## Pitch - Draft Version

Encontrar un parqueadero dentro del campus universitario puede convertirse en una experiencia frustrante y sin sentido. Demasiados estudiantes de EAFIT tienen su vehículo, y en hora pico de la universidad muchos deben hacer largas filas para ingresar a los parqueaderos. Para los visitantes, universitarios y demás usuarios beneficiados llegan sin saber si hay espacios disponibles, si podrán entrar rápidamente a la universidad y terminan recorriendo diferentes zonas, generan congestión y pierden tiempo que podrían dedicar a sus clases o actividades o incluso perdiendo sus clases a las cuales debieron llegar a tiempo.

Para responder a esta necesidad nace *Parqueando Ando* desarrollado por Alejandro Cifuentes, David Zapata, Nicolás Moreno y Jerónimo Escobar; Una aplicación web diseñada para mostrar el estado de los parqueaderos del campus en tiempo real. Además de consultar la disponibilidad, los usuarios podrán recibir recomendaciones sobre el mejor parqueadero según su ubicación y nivel de ocupación, visualizar tiempos estimados de espera y acceder a información que les permita tomar mejores decisiones antes de ingresar al campus y ser productivos con su tiempo.

Nuestra propuesta busca optimizar el uso de los espacios de estacionamiento, reducir el tiempo de búsqueda y mejorar la experiencia de movilidad dentro de la universidad. Al ofrecer información centralizada y actualizada, tanto estudiantes como visitantes podrán planificar mejor su llegada, disminuyendo la congestión, el tiempo y estrés empleado, además de aprovechar de forma más eficiente la infraestructura existente.

Actualmente nos encontramos en la etapa de planeación, diseño y fase inicial del desarrollo de la aplicación web donde hemos definido el problema, la propuesta de solución y las funcionalidades principales que tendrá la aplicación (ampliar, cambiar esto para describir la fase de entrega ).

Con Parqueando Ando transformamos un proceso incierto, repetitivo, estresante en una experiencia rápida, informada y eficiente, buscando ofrecer una solución práctica que beneficie tanto a los estudiantes como a la universidad, contribuyendo a una movilidad universitaria más inteligente, rápida y eficiente.