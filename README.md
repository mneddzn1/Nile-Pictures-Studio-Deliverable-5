# Nile Pictures Studio - Deliverable 5

**Course:** C-SW312 Introduction to Software Engineering, Fall 2026

**Team:** 29

This is the last deliverable of our project, a system that helps a film studio plan its shooting schedule. In the earlier deliverables we worked out what the system should do and what the screens look like. In this one we design how it works inside, then turn part of that design into real Java code.

## What we're doing

1. We sorted our 23 use cases into simple, moderate and complex, and picked 12 of them (4 from each group).
2. For each of the 12, we draw a small class diagram step by step, then add one more thing depending on how hard it is: CRC cards for simple, a communication diagram for moderate, and a sequence diagram for complex.
3. We put all 12 together into one final class diagram, and make a package diagram from it.
4. We generate the Java skeleton from the final class diagram and fully code 2 of the complex use cases, connected to a database.

## Who does what

| Member | Use cases | Other work |
|---|---|---|
| Mostafa Elnagar | View shooting schedule, Manage equipment inventory, Book rented equipment | Use case table, package diagram, Java skeleton, GitHub and Jira |
| Tarek Hussein | Manage crew details, Approve schedule exception, Compare shooting schedule options | Final class diagram and the report |
| Ahmed Sami | Confirm a call sheet, Keep actor availability & contract details, Prepare and send call sheets | Java code for call sheets |
| Adham Shams | Update scene progress, Keep track of locations & permits, Create the shooting schedule | Java code for creating the schedule |

## What's in here

| Folder | What's inside |
|---|---|
| `report` | The use case table. The final report goes here too |
| `models` | Our diagrams, CRC cards and use case descriptions, one folder per member |
| `java` | The Java code |
| `Jira-screenshots` | How we split and tracked the work |

We're still working on it, so some parts aren't uploaded yet. Right now it has the use case table, Mostafa's 3 use cases and the Jira screenshots.

## How to open the files

- `.mdj` files are full StarUML projects, just open them in StarUML.
- `.mfj` files are pieces of a StarUML project. They open as code if you double-click them, so import them from inside StarUML instead: File > Import > Fragment.
- `.docx` files open in Word.
