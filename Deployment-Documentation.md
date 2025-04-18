= Deployment Guide - Gift Reminder App


== 1. Prerequisites

=== 1.1 Tools & Frameworks
* .NET SDK 9.0 or later
* Git (for source code cloning)
* Optional: Docker (for container deployment)

=== 1.2 Platforms Supported
* Windows (.exe)
* Linux/macOS (self-contained binary)
* Source-based execution on all platforms

== 2. Cloning the Repository

[source,bash]
----
git clone https://github.com/your-org/gift-reminder.git
cd gift-reminder
----

== 3. Build Instructions

=== 3.1 Build for Development
[source,bash]
----
dotnet build
----

=== 3.2 Build and Run Tests
[source,bash]
----
dotnet test GiftReminder.Tests/GiftReminder.Tests.csproj
----

== 4. Creating a Self-Contained Executable

=== 4.1 Windows (x64)
[source,bash]
----
dotnet publish GiftReminder/GiftReminder.csproj \
  -c Release -r win-x64 --self-contained true \
  -p:PublishSingleFile=true -o ./publish/win
----

=== 4.2 Linux (x64)
[source,bash]
----
dotnet publish GiftReminder/GiftReminder.csproj \
  -c Release -r linux-x64 --self-contained true \
  -p:PublishSingleFile=true -o ./publish/linux
----



=== Output
The published binaries will be in the `./publish/{platform}` folders:
* Windows: `gift-reminder.exe`
* Linux/macOS: `gift-reminder`

== 5. Directory Structure

[plantuml]
----
folder GiftReminder {
  file GiftReminder.csproj
  folder bin
  folder Data
  folder Services
  folder Models
}

folder GiftReminder.Tests {
  file GiftReminder.Tests.csproj
  folder bin
  folder ProgramTests.cs
  folder DataServiceTests.cs
}
----

== 6. Running the Application

=== 6.1 Linux/macOS
[source,bash]
----
chmod +x gift-reminder
./gift-reminder
----

=== 6.2 Windows
[source,bash]
----
gift-reminder.exe
----

