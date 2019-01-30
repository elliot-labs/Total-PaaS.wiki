# Total Server Architecture

## Data Storage

Total Server has two main data storage systems:
 - Database
   - The database holds user configurations, contacts and other non report related items excluding the initial client bootstrap settings.
   - The database is run on Microsoft SQL Server 2008.
 - Files
   - The files store everything from the workstation binaries to the report files.
   - Files can be accessed in one of two file shares `TOTAL Data Share`, and `TOTAL Program Share`.
   - The program share has the workstation binaries and boot strap xml files.
   - The data share has the database connection xml file, reports and images.

## Networking

Total Server has two channels that the clients communicate with it:
 - SQL Server
 - Server Message Block (SMB/File Share)

## Notes:
 - This guide does not cover standalone architecture. (E.G. Standalone use SQLite for database)