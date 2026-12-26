# Nile Pictures Studio - Deliverable 5

**Course:** C-SW312 Introduction to Software Engineering, Fall 2026

**Team:** 29

This is the last deliverable of our project, a system that helps a film studio plan its shooting schedule. In the earlier deliverables we worked out what the system should do and what the screens look like. In this one we designed how it works inside, then turned part of that design into real Java code.

## What we did

1. We sorted our 23 use cases into simple, moderate and complex, and picked 12 of them (4 from each group).
2. For each of the 12, we drew a small class diagram step by step, then added one more thing depending on how hard it is: CRC cards for simple, a communication diagram for moderate, and a sequence diagram for complex.
3. We put all 12 together into one final class diagram, and made a package diagram from it.
4. We made the Java skeleton from the final class diagram and coded 2 of the complex use cases, connected to a database.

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
| `Mostafa` | Use case table, package diagram, and the diagrams, CRC cards and descriptions for Mostafa's 3 use cases |
| `Tarek` | The final report (PDF and Word), the final class diagram (`D5_final.mdj`), and the diagrams, CRC cards and descriptions for Tarek's 3 use cases |
| `Ahmed` | The diagrams, CRC cards and descriptions for Ahmed Sami's 3 use cases |
| `Adham` | The diagrams for Adham's 3 use cases |
| `Java` | The full Java project, with Ahmed's and Adham's code together in one `src` folder |
| `Jira-screenshots` | How we split and tracked the work |

## The Java code

The code is split into 3 layers, same as the package diagram:

- `view` has the screens
- `domain` has the main classes, with the controllers inside `domain/controller`
- `dataaccess` has the classes that read from and save to the database

The 2 use cases we coded are:

- **Create the shooting schedule** (Adham), run `view/ScheduleBuilderView.java`
- **Prepare and send call sheets** (Ahmed), run `view/CallSheetScreen.java`

The other classes are only the skeleton.

To run it you need the Microsoft JDBC driver for SQL Server, and a file called `db.properties` next to `src` with the database login in it:

```
db.server=
db.name=
db.user=
db.password=
```

We didn't upload our own `db.properties` because it has the password in it.

## How to open the files

- `.mdj` files are StarUML projects, just open them in StarUML.
- `.docx` files open in Word.
