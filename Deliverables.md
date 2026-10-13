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
<img width="2000" height="2000" alt="component_diagram_final" src="https://github.com/user-attachments/assets/7b8b16c3-05b4-497c-be7f-794c72e6028e" />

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

### logo

<img width="1408" height="768" alt="656640033-223209fa-6523-4ed2-a65a-8b82c855f15e (2)" src="https://github.com/user-attachments/assets/d3b18176-b006-41e5-bfd2-5d7f63b9d9ef" />

### Slogan
Parquea. Sigue. Aprende.

### Color palette
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/0730d6e5-6213-4bcf-a924-b4d83506e058" />

### Screenshots of the main interfaces

<img width="1480" height="762" alt="image" src="https://github.com/user-attachments/assets/0435178c-2436-4f83-9e5c-f845443b79c3" />

<img width="1476" height="766" alt="image" src="https://github.com/user-attachments/assets/8aa3a62f-5938-47fb-85d8-dd604a5f4adc" />

<img width="1478" height="766" alt="image" src="https://github.com/user-attachments/assets/1f6ca7bc-07a0-4862-a569-2b70a4ed5d2e" />

<img width="1480" height="766" alt="image" src="https://github.com/user-attachments/assets/e9656033-e7fd-4a81-9335-695e586541db" />

<img width="1478" height="765" alt="image" src="https://github.com/user-attachments/assets/f12fabdb-116f-4766-8cde-3a9a06890616" />

## video
https://youtu.be/cLq--h6p38w
