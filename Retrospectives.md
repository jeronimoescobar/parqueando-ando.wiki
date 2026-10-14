#  Retrospective — Deliverable 2 (D2)

### 1. Continue (Good practices)
* Maintaining a modular app architecture (`core`, `reports`, `administration`) for clear separation of concerns.
* Running automated unit tests prior to merging to `main` to prevent regressions.
* Utilizing dynamic properties and real-time UI updates for parking occupancy calculations.
* Following structured version control practices with descriptive commit messages.

###  2. Start (Improvements)
* **UI Typography Scaling:** Increasing font sizes across card headers, status badges, and details to resolve readability issues highlighted during feedback.
* **Mobile-First Responsive Design:** Formally adapting and verifying all views for mobile devices, ensuring maps, accordions, and buttons are touch-friendly.
* **Touch-Friendly Buttons:** Expanding tap target sizes for interactive actions (reporting car, motorcycle, or PMR spots) to improve usability on smartphones.
* **Cross-Device Testing:** Testing UI components regularly on mobile viewports throughout the sprint rather than only at the end.

###  3. Stop (Bottlenecks)
* Stop designing layouts exclusively for desktop screens without early mobile testing.
* Stop leaving typography scaling and visual accessibility adjustments until the final presentation phase.
* Stop using fixed pixel widths that prevent fluid responsive scaling on smaller viewports.

#  Retrospective — Deliverable 3 (D3)

### 1. Continue (Good practices)

* User-Centric UI/UX Modernization: Keep refining the interface into a production-grade experience by polishing layout aesthetics, standardizing styling components, and eliminating internal requirement identifiers (e.g., raw "FR" tags) from end-user views.

* Responsive Architecture & Mobile-First Adaptation: Continue optimizing templates, navigation, and interactive parking views for mobile and touch devices, ensuring consistent ergonomics across various screen viewports.

* Continuous Test-Driven Quality Assurance: Maintain the practice of running comprehensive automated regression suites across core features, account lifecycle flows, and community reporting before integrating changes into the main branch.

###  2. Start (Improvements)

* Early Data Contract Definition & Input Constraints: Establish domain-level validation rules from sprint planning (e.g., realistic 30-character username bounds, mandatory email registration, and non-empty payload checks) rather than adjusting schema constraints retroactively.

* Self-Descriptive Web Interface & Cognitive Ergonomics: Enhance application learnability by introducing intuitive visual cues, explicit mandatory field indicators (*), contextual helper text, and clear parking status cards so first-time users can navigate without friction.

* Proactive Client-Side Form Validation: Implement real-time client-side feedback and inline field validation to guide user input prior to form submission, ensuring immediate understanding of input criteria.

###  3. Stop (Bottlenecks)

* Ambiguous Error Feedback & Trial-and-Error User Discovery: Stop allowing users to encounter system limitations, format rejections, or missing required fields only after submitting requests; eliminate all ambiguity regarding form constraints.

* Permissive Framework Defaults: Cease relying on generic framework defaults (e.g., excessively long 150-character username limits or optional contact fields) that compromise data cleanliness and lead to downstream inconsistencies.

* Unclear Authentication Prerequirements: Avoid ambiguous navigation states where unauthenticated users encounter blocked actions unexpectedly; ensure prerequisites (such as logging in to submit community reports, save favorite parking lots, or contact support) are communicated explicitly and proactively.