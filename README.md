# BuildSim: Construction Project Simulator

## Project Description

Construction projects can fall behind schedule or exceed their budgets when deliveries arrive late, workers are absent, equipment fails, or weather interrupts work. Project information is often kept in separate notes and spreadsheets, making it difficult to see how a recorded problem affects planned task dates and estimated costs.

BuildSim is a Java desktop application for organizing construction project records and reviewing schedule and cost changes as project information is updated.

## Problem Being Addressed

Small construction projects may track schedules, resources, deliveries, and costs in separate notes or spreadsheets. This makes it difficult to keep information up to date and understand how delays affect the project. BuildSim brings these records together in one application and updates its reports when project data changes.

## Project Objectives

### General Objectives:
	To develop a Java desktop application that organizes construction project records, tracks task progress, records project problems and daily notes, and presents schedule and cost summaries.

### Specific Objectives
  1. Allow a user to create or reopen a project with its name, start date, target end date, and budget.
  2. Record and maintain workers, machines, materials, shipments, absences, problems, and tasks.
  3. Allow users to edit material details, shipment details and status, task dates, and task progress.
  4. Recalculate adjusted task dates when a weather, machinery, or shipment-delay problem is recorded, taking task completion into account.
  5. Provide a daily report with calculated worker attendance, salary, schedule-based completion estimates, recorded problems, and optional user-written notes.
  6. Summarize material, salary, and machine costs against the project budget and show task timing in a Gantt chart.
  7. Save project records locally in CSV format and demonstrate Java classes, collections, validation, exception handling, and the four OOP principles.

## Target Users

| **Target User** | **How They Will Use The System** |
|---|---|
| Project Managers and Constructors | Enter project records, review task progress, and see how recorded problems affect planned dates and estimated costs. |
| Site Engineers and Planners | Record delays and review adjusted dates, daily reports, and cost summaries while planning project work. |
| Students and Instructors | Explore a Java OOP application that models project resources, tasks, problems, reports, and CSV persistence. |

## Main Features

| **Feature** | **Description** |
|---|---|
| Project records | Create and reopen a project with dates and a budget. Changes are saved in a project CSV file. |
| Resource and shipment tracking | Manage workers, machines, materials, and shipments, including shipment status. |
| Task progress | Add and edit task names, planned dates, and percent complete. |
| Recorded problems | Add weather, machinery, and shipment-delay problems with a date and days lost. Schedule calculations adjust unfinished tasks. |
| Cost and Gantt chart | Review estimated material, salary, and machine costs and see planned dates, delay days, and completion on a Gantt chart. |
| Daily report and notes | Review calculated daily rows and add or update an optional note describing what happened or was accomplished. |
| Optional AI assistant | Use a Gemini-powered assistant to interpret supported requests for adding records. Users review and confirm proposed commands before they are applied. |

## Technologies Used

- Java 17 or newer
- Java Swing for the desktop interface
- Java `HttpClient` for optional Gemini Assistant requests
- CSV files for local project storage
- Git and GitHub for source control and team collaboration

The program uses no third-party Java libraries to compile.

## Team Members and Roles

| Team member | Role | Responsibilities |
|---|---|---|
| Abdon, Alessandra Ashanti M. | Project Liaison | Coordinates team communication, and manages external requirements and submissions. |
| Alvar, Kaixer Emmanuel Oscar Antonio M. | Codebase Integrator |Manages Git/Github repository workflows and ensures end-to-end system integration. |
| Dita, Marc Andrei L. | Documentation | Writes the README.md, user guides, code comments, and final project reports and screenshots. |
| Maldonado, Steve Andrei S. | Systems Architect | Designs the core object-oriented structure, data models, CSV file storage logic, and overall system workflow. |

## OOP Concepts Demonstrated

| **OOP Concept** | **How It Will Be Used** |
|---|---|
| Classes and Objects | The program models projects, workers, machines, materials, shipments, absences, problems, tasks, and daily notes as Java objects. |
| Methods | Methods validate data, calculate costs and adjusted dates, save and load CSV records, refresh tables, and handle user actions. |
| Encapsulation | Model fields are private. Constructors validate values, and getters and specific methods control access to object data. |
| Inheritance | Worker, Machine, and Material extend the Resource class. WeatherProblem, WorkerAbsence, and MachineryBreakdown extend the Problem class. Assistant command classes extend Command. |
| Polymorphism | Schedule cost calculations call getCost on Resource objects. Project saving calls methods from CsvRecord objects. Problem and command subclasses provide behavior through overridden methods. |
| Abstraction | Resource, Problem, and Command are abstract classes. CsvRecord and Interpreter are interfaces that define shared behavior. |
| Collections and Data Handling | ArrayList collections store project records. CSV files provide local persistence. |
| Exception Handling | InvalidInputException reports invalid values. Date parsing, number parsing, and file operations are handled so errors can be reported to the user. |

## Instructions for Running the Program

### Requirements

- Install JDK 17 or newer.
- Internet access and a Gemini API key are needed only for the optional Assistant.

### Compile and run on Windows PowerShell

Open PowerShell in the `BuildSim` folder, which contains the `src` folder, then run:

```powershell
New-Item -ItemType Directory -Force out | Out-Null
javac -d out src\*.java
java -cp out BuildSim
```

Compile all Java source files together. Alternatively, open `src/BuildSim.java` in an IDE configured with JDK 17 or newer and run its `main` method.

### Optional Gemini Assistant setup

The application checks the `GEMINI_API_KEY` environment variable, `gemini-key.txt` in the run folder, or `src/gemini-key.txt`. The local key file is ignored by Git. Configure the key locally; never put it in Java source, commit it, or distribute it with the desktop app. A desktop application cannot keep an embedded shared key secret. Without a configured key, the Assistant is unavailable, but the other features continue to work.

Optional settings:

| Environment variable | Purpose | Default |
|---|---|---|
| `GEMINI_API_KEY` | Gemini API credential | None |
| `GEMINI_MODEL` | Gemini model name | `gemini-flash-lite-latest` |
| `GEMINI_BASE_URL` | Gemini API base URL | `https://generativelanguage.googleapis.com/v1beta` |

## Sample Screenshots

![Project overview screenshot](<screenshots/Project Overview Tab.png>)

![Gantt chart screenshot](<screenshots/Gantt Chart Tab.png>)

![Daily report and costs screenshot](<screenshots/Daily Reports Tab.png>)

## Known Limitations

- Data is stored in local CSV files. There is no database, cloud synchronization, user login, or multi-user editing.
- The simple CSV format sanitizes commas and line breaks in saved text.
- Schedule and cost figures use simplified assumptions. Sundays are non-working days, absent workers are excluded from that day's salary, and machine rates are applied for each working day.
- The daily completion estimate is based on task dates, not measured construction quantities.
- The Assistant requires internet access and an owner-configured Gemini API key. Gemini can misunderstand a request, so users should review proposed commands before confirming them.
- The application is a desktop program and is not designed for mobile or web browsers.

## Future Improvements

- Use a database or a robust CSV library and add backup and export options.
- Add task dependencies, configurable workdays, weekends, and holidays to schedule calculations.
- Add material usage history, shipment history, search, and filtering.
- Add automated tests and improve the process for recording test evidence.
- Provide centrally managed AI access through a secure service if shared Assistant access is required.

## Project Contributors

List every person who made an actual contribution to the project. Include technical and documentation work, and provide GitHub evidence when available.

| Contributor | Contribution |
|---|---|
| Abdon, Alessandra Ashanti M. | Coordinated project milestones, verified functional requirements across tabs, and assisted with workflow testing (`@aokijin`/commits). | 
| Alvar, Kaixer Emmanuel Oscar Antonio M. | Managed repository integration, resolved merge conflicts, and connected frontend UI components with backend logic (`@alvarKaixer`/commits). | 
| Dita, Marc Andrei L. | Authored and formatted README.md documented setup/usage instructions, and captured application screenshots (`@andreiii122`/commits). | 
| Maldonado, Steve Andrei S. | Architected OOP data models, CSV storage persistence, and project/task calculation logic (`@nahoyaa`/commits). | 
