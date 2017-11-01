### Prerequisites

* Supported Linux Operating Systems: RHEL 7, Ubuntu (14.04, 16.04 or 17.04), Debian (8 or 9), Fedora 26, CentOS, or SUSE (Ubuntu 16.04 is recommended).
* Supported Windows Operating Systems: Windows 7 or higher.
* Supported Mac Operating Systems: See .NET Core Website for details (link below).
* [ASP.NET Core 2.0](https://www.microsoft.com/net/core) - .NET Core can be run on any of the listed operating systems above. Install the 2.0 SDK.
* [MySQL Server Community Edition 5.7+](https://dev.mysql.com/downloads/mysql/)

### Installing (Compiling from Source)

1. Install all above prerequisites to your production or development system, ensuring that .NET Core is installed properly.
2. Setup a mySQL database using one of the provided SQL files in 'SQLStuff' folder. See the section 'Setting Up The Database' on getting this installed, if you require help.
3. Clone the repository into the local development folder of your choice.
4. Within the WebApp\WebApp folder, create a new folder (not tracked by Git) called 'Properties', and within that folder, copy the 'launchSettings.json' file from the 'SQLStuff' folder.
5. Edit the 'launchSettings.json' file and look for the setting called "BUHCS" which will be found in two places. In both places, edit the connection string to match your SQL server and database credentials. Alternatively, if you are using Visual Studio on Windows, going to the Properties section of the project, and clicking on the "Debug" tab will also allow you to edit the environmental variable.
6. To run the application (this is how to do it after making edits, too), simply enter `dotnet run` on the command line, from within the 'WebApp\WebApp' folder. This will restore packages, build the project, and run it in your default browser.
7. You should see a printout of the port the web application is locally running on (by default, http://localhost:5000). Use CTRL+C to exit the application.
8. Navigate to the printed URL to view the application, if the command line utility doesn't do so for you automatically.

### Setting Up The Database

1. Begin by installing mySQL 5.6 or higher (community edition is fine) to your local machine.
2. After installing a mysql server instance, create a user (or just use root if you wish) and an empty database.
3. There are two SQL dump files located in the 'SQLStuff' folder of the repository. `structure.sql` will populate your database with the necessary empty tables. `struct-and-data.sql` will populate your database with demo data, which can be used for development and testing purposes (people forking the repo are best to use this latter file).
4. Using the dump file of your choice, run the contents of the SQL file as a query against your newly created database.

### Troubleshooting
The most common error you may see initially is something along the lines of an error when signing in saying no table named "Accounts" exists. If you see this error, it means your machine is looking for table names that are capitalized vs lower case (or vice versa). Go into your SQL database that you created locally and update all the table names to the inverse of whatever they currently read (eg if it says 'accounts' change to 'Accounts'). Make sure to do this for *all* tables.