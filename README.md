# CS-360 - Mobile Architecture &amp; Programming

This repository contains my portfolio artifact for CS-360: Mobile Architecture & Programming at Southern New Hampshire University. The project demonstrates my ability to design and develop a functional Android mobile application using user-centered design principles, persistent data storage, runtime permissions, and iterative testing.

## Project Overview

For this course, I designed and developed **Impetus**, a personal weight-tracking Android application. The goal was to give users a simple way to record their weight, establish a goal weight, monitor progress over time, and receive feedback as they work toward that goal. The application was designed around the need for quick, straightforward data entry while still providing enough information for users to recognize trends and stay engaged with their progress.

## What screens and features were necessary to support user needs and produce a user-centered UI?

The application includes account creation and login, a dashboard, weight-entry functionality, weight history, progress tracking, and settings. Users can add, edit, and delete weigh-ins, view recent entries and progress information, establish a goal weight, and optionally enable SMS notifications.

I designed the interface so that common actions require as little effort as possible. Information is organized into clearly defined sections, navigation and controls remain consistent between screens, and the dashboard prioritizes the information a user is most likely to want at a glance. During development, I continued refining spacing, layout, button placement, and the organization of information rather than treating the original UI design as something that could not change. This helped the final interface remain both functional and easy to understand.

## How did I approach the process of coding the application?

I approached development incrementally rather than attempting to build the entire application at once. I broke larger requirements into smaller features, implemented them individually, and tested each feature before moving forward. This was especially useful when working with persistent data, navigation, RecyclerView components, and SMS permissions because problems could be isolated to a relatively small portion of the application.

This approach also made debugging more manageable. When something did not behave as expected, I could focus on the most recent change rather than searching through the entire application. I plan to continue using this incremental development and testing strategy in future projects because it reduces the complexity of troubleshooting and makes it easier to identify regressions.

## How did I test to ensure the code was functional?

I repeatedly tested the application in the Android Emulator throughout development instead of waiting until the project was complete. I tested individual workflows such as creating an account, logging in, entering and modifying weight records, deleting records, setting goals, navigating between screens, and handling SMS permissions. I also tested how the application responded when permission was granted or denied rather than assuming only the expected path would occur.

This process was important because successful compilation does not guarantee that an application behaves correctly from the user's perspective. Testing revealed issues involving layouts, state changes, permissions, and interactions between different components that would not necessarily have been apparent from reviewing the code alone. Repeated testing also gave me confidence that changes made to one feature did not unintentionally break another.

## Where did I have to innovate to overcome a challenge?

One of the more challenging parts of development was connecting features that initially existed as separate requirements into a cohesive application. Weight records needed to persist in the database while also appearing correctly in the history and dashboard interfaces, and changes to those records needed to remain synchronized throughout the application. The SMS feature presented another challenge because the application had to request Android runtime permission, respond appropriately to the user's decision, and continue functioning even when SMS permission was denied.

Solving these problems required thinking beyond individual screens and considering how data and application state moved through the entire user experience. Rather than designing each requirement in isolation, I had to make the different components work together as parts of one application.

## What component best demonstrates my knowledge, skills, and experience?

I am particularly satisfied with the application's data-management workflow. Users can create weight records, retrieve them from persistent SQLite storage, display them through the interface, and edit or delete them while keeping the application's displayed information current. This functionality connects the user interface, application logic, and persistent data layer rather than demonstrating only one isolated Android development skill.

The completed application represents the progression from initial user requirements and UI planning through implementation, debugging, testing, and refinement. More importantly, the project reinforced that successful mobile development is not simply about making features work. Those features also need to behave predictably and support the way a user will actually interact with the application.

## Repository Contents

This repository includes the completed **Impetus** Android application project developed for CS-360, including the finalized user interface and application source code.

## Technologies and Concepts

* Java
* Android Studio
* Android SDK
* XML layouts
* SQLite
* RecyclerView
* Persistent local data storage
* Runtime permission handling
* SMS integration
* User authentication
* CRUD operations
* User-centered mobile UI design
* Android Emulator testing
