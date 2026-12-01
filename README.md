<h1 align="center">
  <img src="resources/PaiheeLogo.png" width="42" align="absmiddle" alt="Pa-Ihee Logo">
  Pa-Ihee
</h1>

<p align="center">
  <b>Comfort Room Availability and Maintenance Monitoring System</b><br>
  <i>Never stall when nature calls.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17%2B-orange?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17+">
  <img src="https://img.shields.io/badge/GUI-Java%20Swing%20%2F%20AWT-blue?style=for-the-badge" alt="Java Swing / AWT">
  <img src="https://img.shields.io/badge/Storage-CSV-lightgrey?style=for-the-badge" alt="CSV Storage">
  <img src="https://img.shields.io/badge/Course-OOP%20101-8A2BE2?style=for-the-badge" alt="OOP 101">
</p>

<p align="center">
  <a href="#-about-the-project">About</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-object-oriented-programming-principles">OOP Design</a> •
  <a href="#-uml-class-diagram">UML</a> •
  <a href="#-how-to-run-the-program">How to Run</a> •
  <a href="#-application-screenshots-and-highlights">Screenshots</a> •
  <a href="#-team-members">Team</a>
</p>

---

## 📖 About the Project

**Pa-Ihee** is a Java-based Comfort Room Availability and Maintenance Monitoring System designed to simplify facility monitoring and maintenance workflows.

The project addresses the inconvenience experienced by building occupants and staff when they visit comfort rooms without knowing whether they are operational or under maintenance. It also helps maintenance personnel organize repair requests, monitor fixture conditions, and maintain records of completed maintenance activities.

Through a graphical user interface, Pa-Ihee allows users to check the availability of comfort rooms across different floors, report problems, and monitor maintenance activities according to their assigned roles. The application is developed using Java and Object-Oriented Programming principles, with CSV files for local data storage.

### 🎯 Project Objectives

The main objective is to develop a Java-based application that helps users check the availability of comfort room stalls and urinals.

Specifically, the system aims to:

- Maintain a list of comfort rooms and their respective locations.
- Display whether comfort room fixtures are working or under maintenance.
- Allow maintenance staff to update fixture statuses and provide maintenance reasons.
- Record the date and time of every maintenance update.
- Maintain a history of repairs and maintenance activities.

---

## Key Features

Pa-Ihee provides the following functionalities:

| Feature                     | Description                                                                                                      |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Comfort Room Overview**   | Displays the six comfort rooms located across three floors of Building A.                                        |
| **Availability Monitoring** | Shows the current condition of comfort rooms, including the working status of stalls and urinals.                |
| **Search and Filter**       | Allows users to find comfort rooms using floor, availability status, and search keywords.                        |
| **Nearest Working CR**      | Recommends a working comfort room based on the user's registered floor.                                          |
| **User Authentication**     | Provides account registration and login using an SR Code and password.                                           |
| **Role-Based Access**       | Displays appropriate features and permissions according to the user's role.                                      |
| **Report an Issue**         | Allows students and faculty/employees to report problems involving fixtures or an entire comfort room.           |
| **Maintenance Queue**       | Organizes unresolved problem reports for maintenance personnel.                                                  |
| **Status Management**       | Allows maintenance staff to mark fixtures as Working or Under Maintenance and provide a reason.                  |
| **Maintenance Logs**        | Displays recorded maintenance activities and repair updates.                                                     |
| **Maintenance History**     | Keeps records of previous maintenance activities, including dates, reasons, statuses, and responsible personnel. |
| **CSV Data Storage**        | Saves account information and maintenance records locally for future use.                                        |

---

## User Roles and Permissions

Pa-Ihee provides different functionalities depending on the user's registered role.

| User Role                | Available Features and Permissions                                                                                                          |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Student**              | View comfort room availability, search and filter comfort rooms, find the nearest working CR, and report problems.                          |
| **Faculty**   | View comfort room availability, search and filter comfort rooms, find the nearest working CR, and report problems.                          |
| **Maintenance Staff**    | View facility information, manage the maintenance queue, update fixture statuses, resolve reports, and access maintenance history and logs. |
| **School Administrator** | Review facility information, monitor maintenance activities, and access maintenance history and logs.                                       |

Each role has specific access permissions to help ensure that system operations are properly organized.

---

## Object-Oriented Programming Principles

Pa-Ihee applies the four fundamental principles of Object-Oriented Programming (OOP) to organize its classes, manage data, and define the behavior of different system components.

| OOP Principle     | Application in Pa-Ihee                                                                                                                                                                                                  |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Encapsulation** | Protects important data by keeping attributes private and allowing access or modifications through appropriate methods. For example, fixture statuses are updated through controlled methods rather than direct access. |
| **Inheritance**   | Allows classes to inherit common attributes and methods from parent classes. `Stall` and `Urinal` inherit from `Fixture`, while `Student`, `Faculty`, `MaintenanceStaff`, and `Administrator` inherit from `User`.      |
| **Polymorphism**  | Allows different classes to implement shared methods according to their specific behavior. For example, different user types have their own menus, while stalls and urinals can display their respective details.       |
| **Abstraction**   | Hides unnecessary implementation details and defines common structures and behaviors. The abstract `User` and `Fixture` classes establish the essential properties and methods that their subclasses must implement.    |

### Other Java Concepts Applied

Aside from the four fundamental OOP principles, the project also demonstrates other Java programming concepts.

| Programming Concept               | Application in Pa-Ihee                                                                                                  |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Classes and Objects**           | Represents comfort rooms, fixtures, users, accounts, and maintenance records as individual objects.                     |
| **Methods**                       | Performs operations such as logging in, updating fixture statuses, reporting problems, and viewing maintenance history. |
| **Exception Handling**            | Handles invalid inputs and errors to prevent unexpected program termination.                                            |
| **Collections and Data Handling** | Uses Java Lists to organize comfort rooms, fixtures, and maintenance records.                                           |
| **File Handling**                 | Reads and writes account information and maintenance records using CSV files.                                           |
| **Date and Time Handling**        | Records the dates and times of maintenance activities and status updates.                                               |

---

## Project Structure

Pa-Ihee follows a modular project structure that separates the system's data models, application logic, user interface, and utility classes.

```text
Pa-Ihee/
│
├── data/
│   ├── accounts.csv
│   └── maintenance_history.csv
│
├── docs/
│   ├── Project-Proposal.pdf
│   └── UML/
│       └── Pa-Ihee-Class-Diagram.png
│
├── resources/
│   ├── Pa-Ihee.pg
│   └── PaiheeLogo.png
│
├── screenshots/
│   ├── ComfortRoomDetails.png
│   ├── LoginScreen.png
│   ├── MaintenanceHistory.png
│   ├── MaintenanceQueue.png
│   ├── ReportAnIssue.png
│   └── Student:FacultyDashboard.png
│
├── src/
│   │
│   ├── model/
│   │   ├── Administrator.java
│   │   ├── ComfortRoom.java
│   │   ├── Faculty.java
│   │   ├── Fixture.java
│   │   ├── IssueReport.java
│   │   ├── MaintenanceRecord.java
│   │   ├── MaintenanceStaff.java
│   │   ├── Stall.java
│   │   ├── Student.java
│   │   ├── Urinal.java
│   │   └── User.java
│   │
│   ├── service/
│   │   ├── Account.java
│   │   ├── AccountStore.java
│   │   ├── HistoryStore.java
│   │   ├── IssueTracker.java
│   │   └── MainSystem.java
│   │
│   ├── ui/
│   │   ├── components/
│   │   │   ├── CheckIcon.java
│   │   │   ├── ChipBar.java
│   │   │   ├── CircleCheck.java
│   │   │   ├── HeaderBar.java
│   │   │   ├── HintTextArea.java
│   │   │   ├── LogoMark.java
│   │   │   ├── RoundedButton.java
│   │   │   ├── RoundedPanel.java
│   │   │   ├── RoundedPasswordField.java
│   │   │   ├── RoundedTextField.java
│   │   │   ├── ScrollColumn.java
│   │   │   ├── StatusBadge.java
│   │   │   └── StyledComboBox.java
│   │   │
│   │   ├── FacilityOverviewView.java
│   │   ├── FloorDetailView.java
│   │   ├── Labels.java
│   │   ├── LoginView.java
│   │   ├── MainFrame.java
│   │   ├── MaintenanceHistoryView.java
│   │   ├── MaintenanceLogsView.java
│   │   ├── MaintenanceQueueView.java
│   │   ├── Navigator.java
│   │   ├── ReportIssueView.java
│   │   ├── ReportSubmittedView.java
│   │   ├── Screen.java
│   │   ├── SignUpView.java
│   │   ├── StudentDashboardView.java
│   │   ├── Theme.java
│   │   └── Ui.java
│   │
│   ├── util/
│   │   ├── TextUtil.java
│   │   └── TimeUtil.java
│   │
│   └── Main.java
│
└── README.md
```

---

## Technologies Used

| Technology                     | Purpose                                                              |
| ------------------------------ | -------------------------------------------------------------------- |
| **Java**                       | Main programming language.                                           |
| **Java Swing**                 | Development of the graphical user interface (GUI).                   |
| **Java AWT**                   | Provides graphical and interface-related functionality.              |
| **Java Collections Framework** | Organizes and manages system data using Lists and other collections. |
| **Java Date and Time API**     | Records maintenance dates and times.                                 |
| **CSV Files**                  | Local storage of user accounts and maintenance history.              |
| **JDK**                        | Compiles and runs the Java application.                              |
| **Git and GitHub**             | Version control and collaborative project development.               |

---

## How to Run the Program

### Prerequisites

Before running Pa-Ihee, make sure you have:

- Java Development Kit (JDK 17 or later recommended).
- A Java IDE such as IntelliJ IDEA, Eclipse, or Visual Studio Code, or a terminal.
- Git (optional, for cloning the repository).

### Method 1: Using an IDE

1. Clone or download the Pa-Ihee repository.
2. Open the project folder in your preferred Java IDE.
3. Make sure the `src` folder is recognized as the source folder.
4. Locate `Main.java` inside the `src` folder.
5. Run the `Main` class.
6. The Pa-Ihee login screen should appear.

### Method 2: Using the Terminal

**Step 1. Clone the repository**

```bash
git clone https://github.com/Khryss19/Pa-Ihee.git
```

**Step 2. Open the project directory**

```bash
cd Pa-Ihee
```

**Step 3. Compile the Java source files**

For macOS or Linux:

```bash
javac -d out $(find src -name "*.java")
```

**Step 4. Run the application**

```bash
java -cp out Main
```

The Pa-Ihee graphical application will launch.

**Important:** Run the application from the root project directory so that the relative `data/` file paths work correctly.

The application creates or initializes the required CSV storage files when needed. Keep the `data/` directory intact to preserve account information and maintenance records.

---

## 🖥️ Application Screenshots and Highlights

| Screen | Preview |
| :--- | :---: |
| **1. Login Screen**<br>Allows users to access the application using their SR Code and password. New users can also create an account. | <img src="screenshots/LoginScreen.png" width="260" alt="Login Screen"> |
| **2. Student / Faculty Dashboard**<br>Displays the comfort room overview, availability information, search and filter controls, and nearest working CR recommendation. | <img src="screenshots/Student%3AFaculty%20Dashboard.png" width="260" alt="Student / Faculty Dashboard"> |
| **3. Comfort Room Details**<br>Shows the individual stalls and urinals inside a selected comfort room, including their current statuses and latest updates. | <img src="screenshots/ComfortRoomDetails.png" width="260" alt="Comfort Room Details"> |
| **4. Report an Issue**<br>Allows students and faculty/employees to submit problem reports by selecting a comfort room, fixture when applicable, issue type, and additional notes. | <img src="screenshots/ReportAnIssue.png" width="260" alt="Report an Issue"> |
| **5. Maintenance Queue**<br>Allows maintenance staff to view unresolved reports and manage repair requests. | <img src="screenshots/MaintenanceQueue.png" width="260" alt="Maintenance Queue"> |
| **6. Maintenance History**<br>Displays recorded maintenance activities, including the date and time, comfort room, fixture, status, reason, and personnel responsible. | <img src="screenshots/MaintenanceHistory.png" width="260" alt="Maintenance History"> |

---

## System Workflow

The general operation of Pa-Ihee follows this process:

1. The user launches the application.
2. The user logs in or creates an account.
3. The system identifies the user's role.
4. The appropriate dashboard and available functions are displayed.
5. Users can view comfort room availability and report problems according to their permissions.
6. Maintenance staff can process reports and update fixture statuses.
7. The system records maintenance updates and their corresponding date and time.
8. Authorized users can review maintenance history.
9. Users can log out when finished.

---

## Project Limitations

Despite its functionalities, Pa-Ihee currently has the following limitations:

- The system does not send notifications, alarms, or messages to users or maintenance personnel.
- It does not monitor water supply, cleanliness, or available supplies such as soap and tissue.
- The nearest working CR recommendation is based on the user's registered floor rather than real-time physical location.
- The application uses local CSV files instead of a centralized online database.

---

## Future Improvements

The following enhancements may be considered for future versions of Pa-Ihee:

- Implement a notification system for new problem reports and maintenance updates.
- Add real-time occupancy monitoring.
- Include monitoring for water supply, cleanliness, soap, and tissue availability.
- Integrate a centralized database for better data management.
- Introduce an online or network-based version to make information accessible across multiple devices.
- Improve location-based recommendations for finding the nearest working comfort room.

---

## Team Members


| Team Member                     | Assigned Role                       | GitHub                                                                     |
| ------------------------------- | ----------------------------------- | -------------------------------------------------------------------------- |
| **Garcia, Richmond Flavian E.** | Back-End Developer / Database Manager                    | [@garciarichmondflavian-eng](https://github.com/garciarichmondflavian-eng) |
| **Magtibay, Khryss Dilwyn S.**  | Project Leader / System Analyst | [@Khryss19](https://github.com/Khryss19)                                   |
| **Saguid, Kristine P.**         | Documentation / UI Designer / GUI Developer  | [@eskups04](https://github.com/eskups04)                                   |

---

## Acknowledgment

We would like to express our sincere gratitude to our instructor, **Ms. Fatima Marie P. Agdon, MSCS**, for her guidance, knowledge, and support throughout the development of this project.

We also acknowledge Batangas State University – The National Engineering University, College of Informatics and Computing Sciences, for providing us with the opportunity to apply our knowledge of Java and Object-Oriented Programming in developing a practical software solution.

Finally, we thank every member of Yearn Inc. for their dedication, cooperation, and contributions to the planning, designing, programming, testing, and documentation of Pa-Ihee.

This project represents our shared effort to apply programming concepts to a real-world problem within our school community.

---


