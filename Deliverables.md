<details>
<summary><strong>Deliverable 1 – Parqueando-ando (Project Definition)</strong></summary>

# Deliverable 1 – Parqueando-ando (Project Definition)
## 1 Introduction
### 1.1 Product perspective

Parqueando-ando is a web application where anyone who needs to park at EAFIT university can be used, including students, faculty, staff and visitors. It serves as a central, collaborative hub where drivers can check and update parking space availability in real time.

**System Interfaces** 

The application runs as an isolated software environment. It maintains no external integrations, data feeds, or API connections with Universidad EAFIT institutional systems (such as academic databases like SIA, campus security networks, or automated parking gate barriers). User authentication, report tracking, and zone availability display are handled entirely within the core Django engine and its local relational database.

**User Interfaces** 

The system presents a responsive web interface built with a standard fluid grid layout, adapting to desktop, tablet, and mobile screen sizes alike. Layouts are constructed using Django HTML templates enhanced with Bootstrap 5 styling and lightweight vanilla JavaScript. All user-facing screens, instructions, and error messages are localized in Spanish (es-co). Interactions rely on standard web navigation and form submissions.

**Hardware Interfaces** 

Parqueando Ando has zero physical hardware dependencies. The platform does not read data from IoT occupancy sensors, license plate recognition cameras, or physical entrance gates. On the client side, the application only requires an internet-connected device (smartphone, tablet, or computer) equipped with a standard web browser.

**Software Interfaces**

**Relational Database & ORM Layer:** 

The application uses Django's Object-Relational Mapper to query and update the SQL database engine (SQLite during local development; PostgreSQL is recommended for a future production deployment).

**Template Rendering Engine:** 

Django's internal template processor compiles dynamic server context into structured HTML documents sent directly to the browser.

**Client Execution Context:** Standard web browsers (Chrome, Safari, Firefox, Edge) process the incoming HTML, CSS, and client-side JavaScript.

**Identity Management:** 

User accounts, password handling, and login sessions are managed via Django's built-in authentication module (django.contrib.auth), using Django's default server-side, signed session cookies.

**Communications Interfaces** 

All client-server exchanges use standard HTTP protocols over TCP/IP. Information refreshes only when a user submits a new report or reloads the page. Authentication state is preserved through Django's default signed, server-side session cookies — not client-side encryption.

**Memory** 

The application is a lightweight, text-based web system, so its memory footprint is expected to be minimal and consistent with a typical small-scale Django application. 

**Operations**

**User-Driven Operations:** 

End users interact with the system by sending HTTP requests to specific route handlers (e.g., submitting an availability report via a POST request, or loading the zone overview page via a GET request).

**Current Status Calculation:** 

The status shown for each parking zone corresponds strictly to the single most recent report submitted for that zone (latest_report()); the system does not aggregate, average, or evaluate multiple reports to compute a status.

**Planned Automated Operations:** 

Periodic maintenance tasks, such as purging outdated report entries, are planned for a future sprint and are not implemented yet.

**Site Adaptation Requirements:** 

The app is designed specifically for the Universidad EAFIT campus and does not need to support multiple institutions or sites. (Planned for a future sprint: deployment to a WSGI-compliant hosting environment such as Render, Railway, or PythonAnywhere, with configuration values such as SECRET_KEY, DEBUG, and DATABASE_URL injected via environment variables.

---

### 1.2 Product Functions

**Display university parking lots:** 

The Parqueando Ando system shall display all the university parking lots.

**Display available parking spaces:** 

The Parqueando Ando system shall display the reported occupancy status (available, limited, or full) for each 
parking lot, including an explicit message when full.

**Display parking lot map:** 

The Parqueando Ando system shall display the location of each parking lot on a map.

**Parking full message:** 

The Parqueando Ando system shall display a message when no parking spaces are available in a parking lot.

**Display parking occupancy status:** 

The Parqueando Ando system shall display an estimated occupancy level for each parking lot instead of an exact count.

**Recommend parking lot:** The Parqueando Ando system shall recommend a parking lot based on its current availability.

**Display estimated waiting time:** The Parqueando Ando system shall display the estimated waiting time for each parking lot.

**External transportation link:** The Parqueando Ando system should provide quick access links to external transportation and carpooling services, allowing users to open platforms such as Uber, DiDi, InDrive, or carpoolservices when parking is unavailable


---

### 1.3 User Characteristics

Parqueando Ando is intended for members of the EAFIT University community and visitors who access the system through a standard web browser. The primary users are students, employees, and faculty who regularly travel to the EAFIT campus, as well as external visitors attending meetings, events, or admissions processes. Students are generally familiar with web applications and often access the system from a smartphone while arriving at or leaving campus, making a simple and efficient interface essential. Employees and faculty have varying levels of technical expertise, so the interface emphasizes straightforward navigation, clear labels, and familiar web interactions. Visitors, who may be unfamiliar with the campus layout, benefit from descriptive parking zone names and location information. The system assumes only basic digital literacy, requires internet access and a modern web browser, and follows common accessibility practices, including readable text, sufficient color contrast, and descriptive labels, to support users with mild visual or motor impairments.

---

### 1.4 Limitations

#### Regulatory Policies
The system shall comply with Universidad EAFIT policies regarding the acceptable use of information systems and the protection of user information. Personal data shall be handled according to applicable Colombian data protection regulations.

#### Hardware Limitations
The system does not depend on dedicated hardware such as parking sensors, cameras, RFID readers, or automatic gate controllers. Users only require a device with Internet access and a modern web browser.

#### Interfaces to Other Applications
The system operates independently and does not integrate directly with Universidad EAFIT systems. External transportation platforms (Uber, DiDi, and InDrive) are accessed only through hyperlinks, and no data exchange is performed.

#### Parallel Operation
The system shall support multiple concurrent users accessing and updating parking information without affecting data consistency.

#### Audit Functions
The system shall record parking availability reports together with the associated user and timestamp to support future auditing and administration.

#### Control Functions
Administrators shall be able to manage parking lots and remove invalid parking reports.

#### Communication Protocols
Communication between clients and the server shall use HTTP/HTTPS over TCP/IP.

#### Quality Requirements
The system shall provide reliable parking information, maintain consistent response times, and present an intuitive user interface compatible with desktop and mobile devices.

#### Criticality
The application is not safety-critical. Temporary failures may reduce usability but do not pose risks to users or university operations.

#### Safety and Security
User authentication shall be managed using Django Authentication. Passwords shall be securely hashed and authenticated sessions shall use signed server-side session cookies.

#### Physical and Mental Considerations
The interface shall use readable typography, sufficient color contrast, descriptive labels, and responsive layouts to reduce user effort and support users with mild visual or motor impairments.

## 2. Software Requirements

### 2.1 Functional Requirements


Description: The application runs on one server in AWS and users reach it through the domain parqueandoando.duckdns.org using HTTPS. The server runs Python 3.12 with Django and has four apps: core (lots, map, search, favorites, history, statistics), reports (user reports), administration (dashboard and report moderation) and accounts (register, login and profile). In production mode the app needs a secret key and the allowed hosts, forces HTTPS and uses secure cookies. The data is saved in a SQLite database and the lot plan images in the media folder. The server connects to two external services: the Metro de Medellín website (web scraping) and an external parking REST API (FR19). The browser loads Bootstrap, Bootstrap Icons, Leaflet, Google Fonts and the OpenStreetMap map tiles by itself, and also opens the Uber, DiDi and InDrive links.

#### Authentication

| ID | Requirement |
|----|-------------|
| FR1–FR4 | User authentication requirements, including user registration, login, profile viewing, and profile management. |

#### Parking Management

| ID | Requirement |
|----|-------------|
| FR5–FR12 | Parking information requirements, including parking lot listing, occupancy status, estimated occupancy, maps, recommendations, search, filters, and parking history. |
| FR14–FR36 | Parking management requirements, including administrator functions, parking reports, validation, parking lot management, statistics, parking space types, and related functionality. |

#### Notifications

| ID | Requirement |
|----|-------------|
| FR13 | User notifications when the status of a selected parking lot changes. |
| FR37 | Quick links to external transportation services, allowing users to access third-party platforms such as Uber, DiDi, or InDrive whenever desired. |

### 2.2 Usability Requirements

#### Performance

| ID | Requirement |
|----|-------------|
| UR01 | The system shall display requested parking information within 3 seconds under normal operating conditions. |
| UR02 | The system shall support multiple concurrent users without significant degradation of performance. |

#### Accessibility

| ID | Requirement |
|----|-------------|
| UR03 | The system shall provide a responsive interface compatible with desktop, tablet, and mobile devices. |
| UR04 | The interface shall use readable fonts, sufficient color contrast, and descriptive labels to improve accessibility. |

### 2.3 Logical Database Requirements

#### Entities

#### Users
Stores user account information including authentication credentials and profile data.

#### Vehicles
Stores information about user vehicles associated with registered accounts.

#### Parking Lots
Stores parking lot information including the parking lot name, location, estimated capacity, occupancy status, estimated waiting time, and supported parking space types.

#### Notifications
Stores user notification preferences and notification records generated by the system.

### Relationships

- One User may register multiple Vehicles.
- One User may submit multiple parking availability reports.
- One Parking Lot may receive multiple parking availability reports.
- One User may receive multiple Notifications.

#### Integrity Constraints

- Every parking availability report shall reference an existing parking lot.
- Every vehicle shall belong to exactly one registered user.
- Parking occupancy status values shall be limited to **Available**, **Limited**, or **Full**.
- Only authenticated administrators shall be allowed to modify parking lot information.

#### Data Retention

Parking availability reports shall be stored for historical reference and auditing purposes. Future versions of the system may periodically remove outdated reports through automated maintenance tasks.

## 3. Video

### Video Link

[Parqueando Ando - Sprint 1](https://www.youtube.com/watch?v=LxYF0J_Tw7g)

### Participants

- Alejandro Cifuentes
- David Zapata
- Nicolás Moreno
- Jerónimo Escobar



</details>

<details>

<summary><strong>Deliverable 2: Solution Design + Functionality Preview</strong></summary>

# Deliverable 2: Solution Design + Functionality Preview

# 1. Architecture & Data

## 1.1 Deployment Diagram

<img width="1533" height="714" alt="image" src="https://github.com/user-attachments/assets/f5116d40-8d4b-4402-8246-bf22677e6786" />

**Description:** The Parqueando-Ando deployment diagram illustrates the system's physical and logical architecture across client devices, an application server, and external cloud services. Client access is provided via web browsers on PC (Windows, macOS) and Mobile (Android, iOS) devices communicating with the Application Server over HTTP/HTTPS. The application server operates on a Python 3.12 environment powered by the Django framework, housing the modular core, reports, and administration applications, alongside an embedded SQLite3 database managing the ParkingLot, ParkingReport, and administrator tables. Additionally, the system integrates third-party cloud services, including jsDelivr CDN for Bootstrap 5.3.3, unpkg CDN for Leaflet.js 1.9.4, OpenStreetMap for campus map tiles, and external mobility services for Uber, DiDi, and InDrive.


## 1.2 Component Diagram

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/197ffff5-c8e0-43e4-b805-8ea2297e3490" />

**Description:** The Parqueando-Ando component diagram organizes the system’s functional requirements across Sprints 1 and 2 into three decoupled software modules: CORE, REPORTS, and ADMINISTRATION. The CORE module handles primary public-facing features, including parking visualization, real-time occupancy status, interactive mapping, lot recommendations, waiting time estimates, capacity breakdowns, and external transport links (FR5, FR6, FR7, FR8, FR9, FR10, FR26, FR27, FR37). The REPORTS module manages community-driven data, processing user submissions for available spaces, occupied spaces, incorrect information, and full-lot notifications (FR21, FR22, FR30, FR28). Finally, the ADMINISTRATION module provides administrative oversight, supporting dashboard analytics, parking data management, and report moderation, such as validating or removing user-submitted reports (FR16, FR17, FR32, FR34).

## 1.3 Data Model

<img width="700" height="400" alt="DM" src="https://github.com/user-attachments/assets/79422221-ef3d-4732-84bb-fa5cf051f634" />

**Description:** The Parqueando-Ando data model uses a modular structure divided into core, reports, and administration. The core module manages the ParkingLot entity with total capacities and vehicle-specific occupancy counts for cars, motorcycles, and PMR spaces. The reports module handles the ParkingReport entity, linked to ParkingLot via a foreign key (lot_id), to record user updates on space availability and report status. Lastly, the administration module defines the administrator entity, enabling staff to manage parking lots and validate or dismiss submitted reports.

## 2. Mockups

The following mockups present the proposed design and functionality of the application as developed and envisioned up to Sprint 2. They provide a visual representation of the main screens, user flows, and features that have been considered throughout the development process.

The mockups include a variety of functionalities related to the management and visualization of construction projects, representing the expected interaction between users and the system.

It is important to note that these mockups were created based on an earlier version of the project requirements and design decisions. Therefore, some elements, screens, or functionalities may change during the subsequent stages of development. The mockups should be considered a reference for the intended user experience and general structure of the application rather than a definitive representation of the final implementation.

As development progresses, the interface and functionality may be adjusted according to technical requirements, feedback, usability considerations, and changes identified during the remaining sprints.

Overall, these mockups serve as a visual reference for the project's current progress and the functionality planned up to Sprint 2.
<img width="1777" height="608" alt="Captura de pantalla 2026-09-01 235024" src="https://github.com/user-attachments/assets/094d87cb-079a-45ff-bb27-1c4be0ec6af7" />
<img width="1681" height="811" alt="Captura de pantalla 2026-09-01 234953" src="https://github.com/user-attachments/assets/a0d038c2-b986-47a0-92f0-47f278af868d" />
<img width="1756" height="577" alt="Captura de pantalla 2026-09-01 234919" src="https://github.com/user-attachments/assets/2c86c2cf-7379-4704-a88f-495a8dc74a6b" />
<img width="1653" height="627" alt="Captura de pantalla 2026-09-01 234911" src="https://github.com/user-attachments/assets/3200fcc2-2533-4864-90b4-e97aa513a800" />
<img width="1697" height="865" alt="Captura de pantalla 2026-09-01 235603" src="https://github.com/user-attachments/assets/af15d23c-4fed-4215-a283-40cdf08352e8" />
<img width="1458" height="530" alt="Captura de pantalla 2026-09-01 235518" src="https://github.com/user-attachments/assets/d4c886a7-f48f-45cd-bca1-18717cd017f1" />


## 3. Video
https://youtu.be/IS8zFNx_2Io

</details>


<details>
<summary><strong>Deliverable 3 – Parqueando-ando (MVP)</strong></summary>

# 1. Architecture & Data

## 1.1 Deployment Diagram
<img width="1200" height="600" alt="deployment_diagram_final" src="https://github.com/user-attachments/assets/38cab903-83f7-4c58-810c-78385fca9aff" />

**Description:** This diagram represents the physical infrastructure and runtime deployment topology of the ParqueandoAndo system. It details the client-server interaction where desktop and mobile users access the platform through standard web browsers over HTTP. Requests are processed by the central Application Server running Python and Django within a dedicated execution environment, which directly interfaces with a local SQLite3 relational database containing all application data models. Furthermore, the architecture illustrates outgoing connections to external third-party nodes, including public CDNs (jsDelivr and unpkg) for frontend dependencies, OpenStreetMap servers for map tiles, and the official Metro de Medellín portal for real-time transit information.
## 1.2 Component Diagram
<img width="1090" height="1870" alt="component_diagram_finalaaa" src="https://github.com/user-attachments/assets/9beb44e2-33fc-4a56-8f75-e4f5bc8d230f" />


**Description:** This diagram illustrates the modular software architecture of the ParqueandoAndo platform, highlighting the separation of concerns across the presentation layer, business logic, and data persistence. It demonstrates how user interactions via responsive web interfaces—built with Bootstrap and Leaflet.js—are coordinated across the four main Django applications: core for parking management and interactive maps, reports for community occupancy updates, administration for system audits and rules, and accounts for secure authentication. Additionally, it models how the backend leverages the Django ORM to query the database and coordinates with external services such as OpenStreetMap tile servers, Metro de Medellín status scraping, and mobility platform links.

## 1.3 Data Model
<img width="1139" height="778" alt="image" src="https://github.com/user-attachments/assets/18200926-dba8-4359-ad9a-9de7a8a7a7d4" />


**Description:** This diagram describes the relational data model of ParqueandoAndo, organized into four Django apps: accounts, administration, core, and reports.

The accounts package introduces the User entity, which represents a registered member of the EAFIT community. It stores authentication data (username, email, password hash) and account creation date. This entity is new for Sprint 3 and supports the registration, login, and profile-management requirements.

The administration package contains the administrator entity (unchanged from Sprint 2), which manages parking lots and validates or discards parking reports. It also introduces ContactMessage, which lets a user send a message to the administrator and stores its resolution status.

The core package holds the central business entities. ParkingLot (unchanged from Sprint 2) stores each lot’s identity, total and per-vehicle-type capacity, and current occupancy. Sprint 3 extends this package with ParkingSpot, representing individual spots within a lot and their real-time occupancy state; FavoriteParkingLot, which links a user to the lots they have bookmarked; ParkingNotificationSubscription, which lets a user opt in to availability alerts for a specific lot; and ParkingRule, which stores usage rules or restrictions per lot.

The reports package contains ParkingReport, carried over from Sprint 2 with the same fields (report type, vehicle type, description, status, timestamps), plus a new reported_by foreign key linking each report to the user who submitted it — reflecting the shift from an admin-only model to a collaborative, user-driven reporting system.

Relationships carried over from Sprint 2: an administrator manages multiple parking lots; a parking lot receives multiple reports; an administrator validates or discards each report.

Relationships added in Sprint 3: a user submits reports, marks lots as favorites, and subscribes to notifications; a parking lot contains multiple parking spots and may have multiple rules; a user can send contact messages, which the administrator attends to.


# 2. Corporate Image

### logo, Color & identity

<img width="1408" height="768" alt="656640033-223209fa-6523-4ed2-a65a-8b82c855f15e (2)" src="https://github.com/user-attachments/assets/d3b18176-b006-41e5-bfd2-5d7f63b9d9ef" />

### Slogan
Parquea. Sigue. Aprende.

### Screenshots of the main interfaces

<img width="1480" height="762" alt="image" src="https://github.com/user-attachments/assets/0435178c-2436-4f83-9e5c-f845443b79c3" />

<img width="1476" height="766" alt="image" src="https://github.com/user-attachments/assets/8aa3a62f-5938-47fb-85d8-dd604a5f4adc" />

<img width="1478" height="766" alt="image" src="https://github.com/user-attachments/assets/1f6ca7bc-07a0-4862-a569-2b70a4ed5d2e" />

<img width="1480" height="766" alt="image" src="https://github.com/user-attachments/assets/e9656033-e7fd-4a81-9335-695e586541db" />

<img width="1478" height="765" alt="image" src="https://github.com/user-attachments/assets/f12fabdb-116f-4766-8cde-3a9a06890616" />

## video
https://youtu.be/cLq--h6p38w

</details>


<details>
<summary><strong> Deliverable 4: PMV + Documentation </strong></summary>

# 1. Validation of Product Vision and Course Requirements

## 1.1. Product Vision Board Validation

| Element | Initial Definition | Achievement Level | Evidence |
| :--- | :--- | :--- | :--- |
| Vision |Our product is a web application for university students or anyone who need real-time information about parking availability on campus. It is called Parqueando Ando and is a web application that helps the user to find the most convenient parking lot before arriving at the university.   Unlike searching for parking without prior information, Parqueando Ando provides real-time parking availability, estimated waiting times, personalized parking recommendations based on the user's destination, and live traffic updates around campus. | Mostly Achieved (95%) |Fully functioning responsive web platform deployed to production on AWS EC2. It features an interactive Leaflet/OpenStreetMap campus map, real-time availability cards for all 4 campus lots (Sur, Norte, Ingeniería, Bloque 33), wait-time estimation, and vehicle-type breakdown (cars, motorcycles, PMR). External traffic scraping (Metro status) was integrated into the dashboard. (Reference: Main dashboard screenshot & deployed application URL). |
| Target group | Anyone who needs to park at EAFIT University, including students, faculty, staff, and visitors. | Fully Achieved (100%) | The platform is publicly accessible without login for rapid guest consultations, while offering role-based authentication for EAFIT students, staff, and campus parking administrators. Vehicle categories cover cars, motorcycles, and accessibility/reduced-mobility spaces.|
| Needs | • Real-time information about parking availability.<br>• A quick and easy way to find available parking lots.<br>• To save time searching for parking.<br>• To avoid arriving late to class because of parking difficulties. | Fully Achieved (100%) |Commuters can check lot status in under 5 seconds before arriving. Implemented automatic 30-second live polling without page reload, visual recommendation badges for the best available lot, and immediate crowdsourced spot reporting. |
| Product | • User registration. (C)<br>• User login. (C)<br>• User profile. (C)<br>• Parking lot list. (M)<br>• Real time parking availability. (M)<br>• Available parking spaces. (M)<br>• Parking occupancy status. (M)<br>• Parking lot map. (M)<br>• Recommended parking lot. (S)<br>• Estimated waiting time. (M)<br>• Search parking lots. (S)<br>• Filter parking lots. (S)<br>• Parking availability history. (C)<br>• Notifications and alerts. (C)<br>• Responsive web interface. (C)<br>• Administrator dashboard. (S)<br>• Parking data management. (S)<br>• Reports and statistics. (C)<br>• RESP API integration. (C)<br>• Secure user authentication. (C) | Fully Achieved (100%) |All  functional requirements across Sprints 1 to 4 were developed, integrated. |
| Business Goals | • Reduce parking search time.<br>• Minimaze traffic congestion.<br>• Provide real time parking information.<br>• Improve the student experience.<br>• Optimize parking space usage. | Mostly Achieved (95%) | Direct parking recommendation (FR9) eliminates blind campus driving. Real-time community feedback loop (FR21, FR22, FR31) keeps spot occupancy fresh during peak morning and evening rush hours.|

## 1.2. Data Analytics Requirement Validation

Parqueando Ando turns the occupancy data it collects into information that helps both drivers and administrators make decisions. The system has three data sources:

the occupancy counters of each parking lot (by vehicle type: cars, motorcycles and reduced-mobility spaces), updated by user reports and by an external REST API;
the reports submitted by users (arrivals, departures and incorrect information), with their type, status and timestamp;
a history of availability snapshots, recorded automatically every time the occupancy of a lot changes.

On top of this data, the project includes several analytics features. A public Occupancy Statistics page shows campus-wide and per-lot occupancy, the most and least occupied lots, occupancy by space type and the arrivals and departures of the last 24 hours, and it refreshes automatically every 30 seconds. An Availability History page shows how occupancy evolved over the last 24 hours, 7 days or 30 days, including the average, peak and lowest occupancy, and the average occupancy by hour of the day to identify peak hours. For administrators, a Reports and Statistics dashboard summarizes user reports by status, type, parking lot and date range. These analyses also feed decision-support features: the recommendation of the lot with the most availability and the estimated waiting time. All of them work on validated data: invalid reports are excluded, and imported values are checked against each lot’s capacity.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
| :--- | :--- | :--- | :--- |
| Occupancy Statistics page (FR33) | Current occupancy and capacity of each lot by space type; user arrival/departure reports from the last 24 hours | Campus-wide occupancy, most and least occupied lots, which space type (cars, motorcycles, reduced mobility) runs out first, and which lots have the most movement | Drivers choose which lot to go to; administrators detect which space type is in short supply |
| Availability History (FR13) | Availability snapshots recorded on every occupancy change (24 h / 7 days / 30 days) | Average, peak and lowest occupancy per lot, and average occupancy by hour of the day (peak hours) | Drivers plan what time to arrive; administrators plan staff and temporary closures during peak hours |
| Reports and Statistics dashboard (FR18) | User reports by status (pending, valid, invalid), type, parking lot and date range | Volume of reports per lot and type, and the share of invalid reports | Administrators prioritize report validation and identify lots where the displayed information is often wrong |
| Parking lot recommendation (FR9) | Real-time occupancy ratio of each lot | The lot with the highest proportional availability at that moment | Which lot a driver should go to right now |
| Estimated waiting time (FR10) | Occupancy percentage of each lot and the average time a vehicle takes to enter | Expected waiting time (none, ~12 min, ~24 min) | Whether to go to the lot now, choose another lot or use alternative transportation (FR37) |
| External availability import (FR19) | Occupancy data from an external REST API (e.g. entry gates or sensors), validated before saving | Occupancy figures that do not depend only on users reporting, which feed the history and statistics above | Keeping the availability shown to users and the analytics accurate without manual updates |

## 1.3. Project Requirements

| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
| :--- | :--- | :--- | :--- | :--- |
| FR1 | The Parqueando Ando system could provide users with the ability to create an account by submitting the required registration information. | Yes | Sprint 3 | Alejandro Cifuentes |
| FR2 | The Parqueando Ando system could provide registered users with the ability to log in using their credentials. | Yes | Sprint 3 | Jerónimo Escobar |
| FR3 | If a user is logged in, then the Parqueando Ando system could provide the user with the ability to view and update their profile information. | Yes | Sprint 3 | David Zapata |
| FR5 | The Parqueando Ando system shall display all the university parking lots. | Yes | Sprint 1 | Alejandro Cifuentes |
| FR6 | The Parqueando Ando system shall display the reported occupancy status (available, limited, or full) for each parking lot, including an explicit message when full. | Yes | Sprint 1 | Alejandro Cifuentes |
| FR7 | The Parqueando Ando system shall display the occupancy status of each parking lot based on its current availability. | Yes | Sprint 1 | David Zapata |
| FR8 | The Parqueando Ando system shall display the location of each parking lot on a map. | Yes | Sprint 1 | Jerónimo Escobar |
| FR9 | The Parqueando Ando system shall recommend a parking lot based on its current availability. | Yes | Sprint 1 | David Zapata |
| FR10 | The Parqueando Ando system shall display the estimated waiting time for each parking lot. | Yes | Sprint 1 | Nicolas Moreno |
| FR11 | The Parqueando Ando system should provide users with the ability to search for a parking lot by name. | Yes | Sprint 3 | Nicolas Moreno |
| FR12 | The Parqueando Ando system should provide users with the ability to filter parking lots based on their availability. | Yes | Sprint 3 | Jerónimo Escobar |
| FR13 | The Parqueando Ando system could display the historical parking availability information for each parking lot. | Yes | Sprint 4 | David Zapata |
| FR14 | If the availability status of a selected parking lot changes, then the Parqueando Ando system could notify the user. | Yes | Sprint 3 | David Zapata |
| FR15 | The Parqueando Ando system COULD adapt its interface and interaction elements to different screen sizes and devices, ensuring that users can easily access parking availability, navigation, and parking-related information without loss of usability or functionality. | Yes | Sprint 3 | Nicolas Moreno |
| FR16 | If an administrator is logged in, then the Parqueando Ando system should provide the administrator with the ability to monitor parking information through a dashboard. | Yes | Sprint 2 | Nicolas Moreno |
| FR17 | If an administrator is logged in, then the Parqueando Ando system should provide the administrator with the ability to manage parking lot information. | Yes | Sprint 2 | Nicolas Moreno |
| FR18 | The Parqueando Ando system could generate reports and statistics about parking lot occupancy. | Yes | Sprint 3 | David Zapata |
| FR19 | The Parqueando Ando system could import parking availability information from an external REST API. | Yes | Sprint 4 | Jerónimo Escobar |
| FR20 | Before granting access to protected features, the Parqueando Ando system could authenticate registered users. | Yes | Sprint 4 | David Zapata |
| FR21 | The Parqueando Ando system should provide users with the ability to report that a parking space has become available. | Yes | Sprint 2 | Alejandro Cifuentes |
| FR22 | The Parqueando Ando system should provide users with the ability to report that a parking space has become occupied. | Yes | Sprint 2 | Alejandro Cifuentes |
| FR23 | The Parqueando Ando system could provide users with the ability to bookmark their preferred parking lots. | Yes | Sprint 3 | Nicolas Moreno |
| FR24 | The Parqueando Ando system shall display the date and time of the latest update for each parking lot. | Yes | Sprint 4 | Alejandro Cifuentes |
| FR25 | The Parqueando Ando system should provide users with the ability to refresh the parking availability information manually. | Yes | Sprint 3 | Nicolas Moreno |
| FR26 | The Parqueando Ando system could display the total parking capacity of each parking lot. | Yes | Sprint 2 | Nicolas Moreno |
| FR27 | The Parqueando Ando system should provide users with the ability to view detailed information about a selected parking lot. | Yes | Sprint 2 | David Zapata |
| FR28 | The Parqueando Ando system shall display a message when no parking spaces are available in a parking lot. | Yes | Sprint 1 | Jerónimo Escobar |
| FR29 | The Parqueando Ando system could display the parking rules and restrictions for each parking lot. | Yes | Sprint 3 | Alejandro Cifuentes |
| FR30 | The Parqueando Ando system could provide users with the ability to report incorrect parking information. | Yes | Sprint 2 | Jerónimo Escobar |
| FR31 | The Parqueando Ando system could store the history of parking reports submitted by users. | Yes | Sprint 4 | Alejandro Cifuentes |
| FR32 | The Parqueando Ando system should provide administrators with the ability to remove invalid parking reports. | Yes | Sprint 2 | Jerónimo Escobar |
| FR33 | The Parqueando Ando system could provide users with the ability to view parking lot occupancy statistics. | Yes | Sprint 4 | Jerónimo Escobar |
| FR34 | The Parqueando Ando system shall validate the information submitted in a parking availability report before updating the parking status. | Yes | Sprint 2 | David Zapata |
| FR35 | The Parqueando Ando system could provide users with the ability to view general information about the university parking facilities. | Yes | Sprint 3 | Jerónimo Escobar |
| FR36 | The Parqueando Ando system should provide users with the ability to contact the administrator through the web application. | Yes | Sprint 3 | Alejandro Cifuentes |
| FR37 | The Parqueando Ando system SHOULD provide quick access links to external transportation and carpooling services, allowing users to open platforms such as Uber, DiDi, InDrive, or carpoolservices when parking is unavailable. | Yes | Sprint 1 | Nicolas Moreno |
| FR38 | Develop a web scraping module to retrieve information from the Metro de Medellín website and display the current line status, service schedules, and relevant news or service updates to users within the application. | Yes | Sprint 2 | Nicolas Moreno |
| FR39 | The Parqueando Ando system should ensure that all implemented functionalities work correctly together by identifying and correcting integration errors, validating data consistency, and maintaining the expected behavior across the application. | Yes | Sprint 4 | Nicolas Moreno |
| FR40 | The Parqueando Ando system should record relevant administrative actions, including parking lot information updates, parking report validation, and deletion of invalid reports. | Yes | Sprint 4 | Nicolas Moreno |
| DEP-01 | The Parqueando Ando system shall be deployed on Amazon Web Services (AWS) to provide users with secure access to the web application through the internet. Objective: Deploy the Django application to a production environment, ensuring secure configuration, persistent data storage, and the correct operation of all implemented functionalities. | Yes | Sprint 4 | Nicolas Moreno |
## 1.4. Deployment Validation

# 2. System design

## 2.1. Deployment View

<img width="1800" height="1065" alt="deployment_view_sprint4_v2" src="https://github.com/user-attachments/assets/3175c870-47b9-4158-a69f-3d04fe50185e" />

Description: The application runs on one server in AWS and users reach it through the domain parqueandoando.duckdns.org using HTTPS. The server runs Python 3.12 with Django and has four apps: core (lots, map, search, favorites, history, statistics), reports (user reports), administration (dashboard and report moderation) and accounts (register, login and profile). In production mode the app needs a secret key and the allowed hosts, forces HTTPS and uses secure cookies. The data is saved in a SQLite database and the lot plan images in the media folder. The server connects to two external services: the Metro de Medellín website (web scraping) and an external parking REST API (FR19). The browser loads Bootstrap, Bootstrap Icons, Leaflet, Google Fonts and the OpenStreetMap map tiles by itself, and also opens the Uber, DiDi and InDrive links.

## 2.2. Implementation View

<p align="center">
  <a href="https://github.com/user-attachments/assets/ccf993cb-764d-4fdd-bcc5-cde72e2eef3b"_blank">
    <img src="https://github.com/user-attachments/assets/ccf993cb-764d-4fdd-bcc5-cde72e2eef3b" alt="Diagrama de Componentes" width="100%" />
  </a>
  <br>
  
</p>


Description: The Component Diagram illustrates the high-level modular architecture of Parqueando-Ando by structuring its 37 functional requirements across four cohesive components: CORE, which centralizes campus mapping, real-time availability, waiting time estimation, search, and parking rules; ACCOUNTS, which acts as the central identity provider managing user registration, authentication, security controls, and profiles; REPORTS, which handles crowdsourced spot reporting and personal report history; and ADMINISTRATION, which provides administrative dashboards, lot data management, report validation, and audit logging. The dashed connector lines explicitly depict the <<requires login>> architectural dependency, highlighting that protected operations across the system strictly rely on the central authentication service (FR2: User login) to ensure security, traceability, and session integrity.

## 2.3. Data Model


<img width="2518" height="1985" alt="data_model_sprint4_v2" src="https://github.com/user-attachments/assets/03129ee8-f509-4f23-9770-a9e7f04a7a82" />

Description: The data model has ten tables in four Django apps. User is the Django user and administrators are users with is_staff. In core we have ParkingLot (capacity and occupancy by vehicle type, location and plan image), ParkingSpot (each spot on the plan), ParkingLotNotice (notices from the administrator), ParkingRule (rules of the lot), FavoriteParkingLot (bookmarks) and ParkingNotificationSubscription (availability alerts). In reports we have ParkingReport (available, occupied or incorrect information, with status pending, valid or invalid) and in administration we have ContactMessage. New in Sprint 4: AvailabilitySnapshot (FR13), which saves the occupied spaces and the date every time the occupancy of a lot changes, and is used for the history page. One user can have many reports, messages, favorites and subscriptions, and one parking lot can have many spots, notices, rules, reports, favorites, subscriptions and snapshots.



# 3. Usability analysis

| Usability Issue | Severity (High / Medium / Low) | Improvement implemented |
| :--- | :--- | :--- |
|Full page reload upon submitting parking reports: Submitting a spot report triggered a conventional POST-redirect-GET cycle, causing users to lose their scroll position and interactive map view. |High | Refactored reporting views to use asynchronous fetch requests with JSON responses and instant DOM reactivity, accompanied by non-intrusive floating toast notifications without refreshing the page.|
| Mobile viewport clipping on parking spot layout maps: On small smartphone screens, interactive lot spot layouts overflowed horizontally, hindering one-handed interaction.| High|e-engineered layout rendering using responsive CSS Grid/Flexbox with percentage-based coordinate mapping (pos_x, pos_y) ensuring adaptive scaling across all screen sizes (FR15) |
|Accidental duplicate report submissions (Spam / Double-clicking): Rapid clicking by impatient users sent multiple counter increments/decrements in quick succession. |Medium |Implemented a 3-minute session cooldown check (check_report_allowed) with defensive HTTP 429 rate-limiting, and added instant button state disabling upon submission. |
|Color-only occupancy indicators for colorblind accessibility: Initial status indicators relied heavily on green/yellow/red badges without explicit text descriptions for high-contrast environments. |Low |Added explicit text badges ("Disponible", "Limitado", "Lleno"), percentage counters, and WCAG AA compliant contrast ratios across cards and detail views. |
|Unclear mandatory fields and missing validation feedback on forms: Registration and administrator contact forms lacked visual indicators for required fields (*) and input constraints (length limits, email formatting), causing unexpected submission errors. |Medium |Added explicit red asterisks (*) for mandatory fields, client-side HTML5 input validation attributes, and inline error feedback that preserves form data upon failed attempts. |

# 5. Executive Project Infographic

<img width="2480" height="3508" alt="image" src="https://github.com/user-attachments/assets/5b233700-487c-4cac-a4e5-e368914aea38" />


# 6. Limitations and Future Work

### 1. Technical Limitations
* **Polling-Based Real-Time Updates instead of WebSockets:** Currently, the frontend refreshes parking availability every 30 seconds using HTTP polling /api/lots/. While effective for moderate traffic, scaling to thousands of concurrent campus users could increase server load compared to a bidirectional protocol like WebSockets (Django Channels).
* **Fragility of External Web Scraping (FR38):** The Metro de Medellín status module relies on headless browser scraping (Playwright/BeautifulSoup). Any structural or CSS changes made to the official Metro website could break the parser and require manual code maintenance, as there is no official public API available.
* **SQLite Database in Single-Instance Setup:** Relying on SQLite limits high-concurrency write operations when multiple users submit occupancy reports simultaneously during peak hours, requiring a migration to PostgreSQL for high-demand production environments.

### 2. Functional Limitations
* **Dependence on Crowdsourced User Reports:** Parking occupancy accuracy relies heavily on community participation (users manually reporting when they park or leave) and administrative validation. If users forget to report their departure, the displayed availability may temporarily diverge from actual physical occupancy.
* **Lack of Direct Hardware Integration (IoT / LPR Barriers):** The system is not connected to EAFIT's physical access control barriers, license plate recognition (LPR) cameras, or ground sensors, meaning occupancy is tracked at the lot level or manual spot level rather than automated sensor detection.
* **In-App Notifications Only:** Availability alerts (FR14) currently work while the user has the web application open, lacking native mobile push notifications or email alerts when the browser is closed.

### 3. Features Planned but Not Completed
* **100% of Product Backlog Functional Requirements Completed:** All functional requirements defined in the official Product Backlog were implemented. However, a couple of extended integrations within those requirements were scoped down to local/in-app implementations due to external constraints:
  * **External Email / Push Delivery for Notifications (FR14 & FR36):** While in-app availability notifications and the administrator contact management panel were fully built inside the platform, external SMTP email delivery and mobile push alerts were not connected to an external mail/push provider.
  * **Live Campus Sensor Feed for the REST API (FR19):** The REST API integration module was implemented to import and process external availability payloads, but connecting it to a live university hardware feed was not possible since EAFIT's physical parking barriers do not expose a public endpoint.

### 4. Future Enhancements
* **IoT & Camera Vision Integration:** Connecting the REST API (FR19) to physical entry/exit barrier counters or computer-vision cameras in each parking lot to automate space counting with 100% accuracy without requiring manual user reports.
* **Predictive Occupancy with Machine Learning:** Utilizing the stored historical availability data (FR13) and report logs (FR31) to train a predictive model that forecasts parking lot occupancy by day of the week, class schedules, and peak hours.
* **Progressive Web App (PWA) & Native Push Notifications:** Converting the responsive web interface into an installable PWA with Web Push API support so commuters receive instant alerts on their phones before arriving on campus.
* **Digital Parking Payment & Plate Restriction Alerts:** Allowing users to register their vehicle license plate in their profile (FR3) to receive automatic alerts on days they have *Pico y Placa* restrictions on campus (FR29).
