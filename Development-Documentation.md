= Gift Reminder App - Developer Documentation
:toc:
:toclevels: 2
:icons: font
:sectnums:

== Project Overview

The Gift Reminder App is a terminal-based application for managing contacts, gift ideas, and occasion reminders. It is implemented in C# and designed to run as a cross-platform console application with persistent data storage.

==  Tech Stack

[cols="1,3", options="header"]
|===
| Technology | Description

| .NET 9
| Application runtime and SDK

| CsvHelper
| Library for reading/writing CSV files

| xUnit
| Testing framework

| Git
| Version control
|===

==  Project Structure

[plantuml]
----
folder GiftReminder {
  folder Models {
    file Contact.cs
    file Gift.cs
  }
  folder Services {
    file DataService.cs
    file ReminderService.cs
  }
  file Program.cs
}
folder GiftReminder.Tests {
  file ContactTests.cs
  file GiftTests.cs
  file DataServiceTests.cs
  file ReminderServiceTests.cs
  file ProgramTests.cs
}
----

== Key Components

===  Models

* `Contact.cs`: Represents a person and their associated gift occasions
* `Gift.cs`: Stores gift idea details (description, status, budget)

=== Services

* `DataService.cs`: Loads and saves data from/to CSV files
* `ReminderService.cs`: Filters and returns upcoming reminders based on event dates

===  Program.cs

Main entry point that displays the menu and handles user interaction.

==  Development Setup

===  Clone the Repository

[source,bash]
----
git clone https://github.com/aliceliudev/CS690_FinalProject.git
cd GiftReminder
----

===  Restore and Build

[source,bash]
----
dotnet restore
dotnet build
----

===  Run the Application

[source,bash]
----
dotnet run --project GiftReminder
----

=== Run Tests

[source,bash]
----
dotnet test
----

==  Data Format

===  contacts.csv

[source,text]
----
Name|Birthday|Phone|OccasionType|CustomOccasionName
Alice|12-25|555-1234|Birthday|
----

===  gifts.csv

[source,text]
----
ContactName|Description|Budget|Status
Alice|Book|20|Planned
----

==  Testing

Unit tests are located in `GiftReminder.Tests`. They use `xUnit` and cover:

- Model logic
- Data persistence
- Reminder filtering
- Menu interaction handling



==  Build and Deployment

See `deployment-guide.adoc` for full deployment instructions.




