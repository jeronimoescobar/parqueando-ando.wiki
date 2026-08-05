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

**Regulatory Policies**
The system shall comply with Universidad EAFIT policies regarding the acceptable use of information systems and the protection of user information. Personal data shall be handled according to applicable Colombian data protection regulations.

**Hardware Limitations**
The system does not depend on dedicated hardware such as parking sensors, cameras, RFID readers, or automatic gate controllers. Users only require a device with Internet access and a modern web browser.

**Interfaces to Other Applications**
The system operates independently and does not integrate directly with Universidad EAFIT systems. External transportation platforms (Uber, DiDi, and InDrive) are accessed only through hyperlinks and no data exchange is performed.

**Parallel Operation**
The system shall support multiple concurrent users accessing and updating parking information without affecting data consistency.

**Audit Functions**
The system shall record parking availability reports together with the associated user and timestamp to support future auditing and administration.

**Control Functions**
Administrators shall be able to manage parking lots and remove invalid parking reports.

**Communication Protocols**
Communication between clients and the server shall use HTTP/HTTPS over TCP/IP.

**Quality Requirements**
The system shall provide reliable parking information, maintain consistent response times, and present an intuitive user interface compatible with desktop and mobile devices.

**Criticality**
The application is not safety-critical. Temporary failures may reduce usability but do not pose risks to users or university operations.

**Safety and Security**
User authentication shall be managed using Django Authentication. Passwords shall be securely hashed and authenticated sessions shall use signed server-side session cookies.

**Physical and Mental Considerations**
The interface shall use readable typography, sufficient color contrast, descriptive labels, and responsive layouts to reduce user effort and support users with mild visual or motor impairments.

---

## 2. Software Requirements

### 2.1 Functional Requirements

#### Authentication

##### FR01

##### FR02

#### Parking Management

##### FR03

##### FR04

#### Notifications

##### FR05

##### FR06

---

### 2.2 Usability Requirements

#### Performance

##### UR01

##### UR02

#### Accessibility

##### UR03

##### UR04

---

### 2.3 Logical Database Requirements

#### Entities

#### Users

#### Vehicles

#### Parking Lots

#### Notifications

#### Relationships

#### Integrity Constraints

#### Data Retention

---

### 3. Video

#### Video Link

#### Participants

#### Covered Topics

---

</details>