# REGICS — Registration and Enrollment Gateway of ICS

A JavaFX desktop course planner for students of the Institute of Computer Science (ICS). Students can browse course offerings, enlist in sections, and see their weekly schedule on a calendar. The app blocks any section whose time conflicts with the student's current schedule.

Built for CMSC 22.

## Features

- **Accounts**: register as a student (BSCS, MSCS, MIT or PhD) and log in. Passwords are hashed with SHA-256.
- **Course catalog**: search the courses of each degree program.
- **Enlistment**: add or remove sections from the 1S 2025-2026 offerings. Time conflicts are caught before a section is added.
- **Calendar view**: a weekly calendar of the enlisted courses, with highlighting.
- **Admin dashboard**: an overview of the course catalogue for administrators.
- **Announcements**, plus **About** and **Credits** pages.

## Project structure

```
src/
├── application/     Main.java (entry point), CSVReader, CSS, course CSV data
├── components/      Data model: User, Student, Admin, Course, DegreeProgram,
│                    PasswordUtils, Save_Load
├── GUIDisplays/     JavaFX screens: Login, Register, LandingPage, Dashboard,
│                    CourseCatalog, EnlistmentUI, CalendarView, AdminDashboard,
│                    Announcement, About, Credits
├── images/          UI images and icons
├── storage/         allUsers.txt (serialized student accounts)
└── module-info.java
```

## Data

| File | Contents |
| --- | --- |
| `application/ics_cmsc_courses.csv` | BSCS courses |
| `application/ics_mscs_courses.csv` | MSCS courses |
| `application/ics_mit_courses.csv` | MIT courses |
| `application/ics_phd_courses.csv` | PhD courses |
| `application/course_offerings.csv` | Sections offered for 1S 2025-2026 (times, days, rooms) |

Fields in the CSV files are separated by `\\`.

Student accounts are saved by Java serialization to `src/storage/allUsers.txt`.

## Requirements

- JDK 17 or later
- JavaFX SDK (`javafx.controls` and `javafx.media`)

## Running

### Eclipse (recommended)

1. Install the e(fx)clipse plugin and download the JavaFX SDK.
2. Import the folder as an existing project (**File → Import → Existing Projects into Workspace**).
3. Add the JavaFX SDK jars as a user library named `JavaFx`.
4. Run `application.Main` as a Java Application.

### Command line

Compile, copy the resources (images, CSS, sound) next to the classes, then run. Run everything from the project root, since the app loads its data with paths relative to it (`src/application/...`, `src/storage/...`):

```bash
javac --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls,javafx.media -d bin $(find src -name "*.java")
```

```bash
(cd src && find . -type f ! -name "*.java" -exec cp --parents {} ../bin/ \;)
```

```bash
java --module-path /path/to/javafx-sdk/lib:bin -m ICSPlanner/application.Main
```

## Default admin account

| Username | Password |
| --- | --- |
| `admin` | `admin123` |

These credentials are hardcoded in `components/Admin.java` and `GUIDisplays/Login.java`. Change them before using the app outside of class.

## Credits

Brought to you by **Candy Jar ni Tita Mayeth**.
