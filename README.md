# Nuttha Limkhunthammo

**Computer Engineering student, Mahidol University**

I build Java interfaces and test how applications handle user actions, from player movement in a Swing game to saving tasks through a REST API. Each project below identifies my contribution and links to the code or test records.

[GitHub profile](https://github.com/Nuttha-lim) · [LinkedIn](https://www.linkedin.com/in/nuttha-limkhunthammo-9b3490407/) · [Java project](#co-valley) · [Application project](#smart-task-manager) · [Carbon credit system](#carbon-credit-trading-system) · [Game testing](#game-testing)

## Skills and evidence

| Area | Evidence |
| --- | --- |
| Java development | [Player state and movement](https://github.com/Nuttha-lim/co-valley/blob/main/src/main/java/Project3_6713120/world/Player.java), [directional character rendering](https://github.com/Nuttha-lim/co-valley/blob/main/src/main/java/Project3_6713120/ui/PlayerLabel.java) |
| UI implementation | [CO Valley Swing scenes and menus](https://github.com/Nuttha-lim/co-valley/tree/main/src/main/java/Project3_6713120/ui) |
| API and database testing | [Postman collection and SQL verification](checks/README.md) for task creation with FastAPI and SQLite |
| Software testing | [Game-testing experience](#game-testing), [CO Valley gameplay checklist](https://github.com/Nuttha-lim/co-valley/blob/main/docs/PLAYTEST_CHECKLIST.md), Smart Task Manager test results ([summary below](#smart-task-manager)) |
| C programming | [Account and project-listing implementation](https://github.com/Nuttha-lim/carbon-credit-system/blob/main/login.c) |
| Frontend and API integration | Flutter application and FastAPI backend, shown in the [live web demo](https://nuttha-lim.github.io/stm-web/) (source code is private; built with AI assistance) |

## CO Valley

**Java 21 · Java Swing · Five-person academic team**

A desktop farming simulation with connected maps, crops, inventory, a shop and local save files.

![CO Valley main menu captured from the running Windows application](https://raw.githubusercontent.com/Nuttha-lim/co-valley/main/docs/screenshots/main-menu.png)

### My contribution

- Designed the game interface.
- Implemented four-direction character movement and directional animation.
- Implemented fence collision and map transitions.
- Carried out gameplay testing.

### Key source files

| Feature | Source |
| --- | --- |
| Movement, direction and player state | [world/Player.java](https://github.com/Nuttha-lim/co-valley/blob/main/src/main/java/Project3_6713120/world/Player.java) |
| Sprite composition and directional animation | [ui/PlayerLabel.java](https://github.com/Nuttha-lim/co-valley/blob/main/src/main/java/Project3_6713120/ui/PlayerLabel.java) |
| Map boundaries and transitions | [ui/PlayableScene.java](https://github.com/Nuttha-lim/co-valley/blob/main/src/main/java/Project3_6713120/ui/PlayableScene.java), [ui/TransitionObject.java](https://github.com/Nuttha-lim/co-valley/blob/main/src/main/java/Project3_6713120/ui/TransitionObject.java) |
| Scene coordination and keyboard input | [GameManager.java](https://github.com/Nuttha-lim/co-valley/blob/main/src/main/java/Project3_6713120/GameManager.java) |

These files belong to the shared team codebase. Other game systems were developed by the team.

**Validation:** all 49 Java files compiled with JDK 21, and startup to the main menu was verified on Windows. The gameplay checklist defines 12 scenarios; execution results are pending.

[Run locally](https://github.com/Nuttha-lim/co-valley#run-locally) · [Architecture](https://github.com/Nuttha-lim/co-valley/blob/main/docs/ARCHITECTURE.md) · [Build records](https://github.com/Nuttha-lim/co-valley/blob/main/docs/VALIDATION.md) · [Gameplay checklist](https://github.com/Nuttha-lim/co-valley/blob/main/docs/PLAYTEST_CHECKLIST.md) · [Team credits](https://github.com/Nuttha-lim/co-valley/blob/main/CREDITS.md)

## Smart Task Manager

**Flutter/Dart · Python/FastAPI · PostgreSQL · Docker**

A task planner that schedules work around available time and daily energy. It supports task entry, energy check-ins, daily planning and calendar views.

### My role

I built this application with AI assistance. My focus was on how Flutter screens connect to API endpoints and how the backend stores and retrieves data. The source code is in a private repository. It includes frontend code, backend services, database migrations and automated tests. You can open the [live web demo](https://nuttha-lim.github.io/stm-web/), which shows the sign-in page first.

### Validation and scope

<!-- TODO before push: these counts come from branch feat/multi-user-backend at f684970 (not yet on main or pushed). Re-check against the final QA report and the deployed build before push. Main had 272 backend and 11 Flutter tests. -->
The recorded Windows run reports **461 backend tests passed (1 skipped), 110 Flutter tests passed and a successful release web build**.

- Backend tests use in-memory SQLite and mocked AI responses.
- Live AI responses, PostgreSQL integration and push delivery require separate integration checks.

A separate [local API check](checks/README.md) verified that the task returned by `POST /tasks` matched the row stored in SQLite. This check used the local STM development copy and a simulated signed-in user.

[Live web demo](https://nuttha-lim.github.io/stm-web/) (sign-in required) · [Web build repository](https://github.com/Nuttha-lim/stm-web) · Source code is private

## Carbon Credit Trading System

**C · Structs · Dynamic memory allocation · File I/O**

A console application for account registration and carbon-credit project listings, built for a university programming course.

### My contribution

I developed the registration, login and project-management functions. Users can add, search and edit project listings, and records are saved to local text files. Arrays grow with `realloc`.

### Validation

The repository records compilation and sample-data checks for registration, login, listing creation, search, editing and reloading.

**Known limitation:** this is an academic prototype, and passwords are stored in plain text. The repository documents this limitation.

[Source code](https://github.com/Nuttha-lim/carbon-credit-system/blob/main/login.c) · [Run instructions and checks](https://github.com/Nuttha-lim/carbon-credit-system)

## Game testing

**Cat vs Cucumber · View Passion**

- Tested each level and documented findings, with screenshots or video.
- Logged bugs in Google Sheets.
- Gave feedback on level difficulty, game balance and usability.

The [CO Valley gameplay checklist](https://github.com/Nuttha-lim/co-valley/blob/main/docs/PLAYTEST_CHECKLIST.md) is a public example of structured test scenarios. It is separate from the Cat vs Cucumber work, and I do not publish that game's internal bug records.

## Additional coursework

**Co-Fastwork · C++:** contributed to an academic job-matching project.

## Contact

[LinkedIn](https://www.linkedin.com/in/nuttha-limkhunthammo-9b3490407/) · [GitHub](https://github.com/Nuttha-lim)
