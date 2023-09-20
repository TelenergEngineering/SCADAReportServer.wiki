Like most ASP.NET Core apps, settings are configured in the appsettings.json file located in the project folder. This is a list of the relevant settings and how to use them.

Locations of the settings will be explained by their path in the appsetting.json file.

Database connection string
Located at "appsetting.json">"Connection Strings">"Default". Should be set to the default database connection string.

For example, if the database is on the same machine, the User ID is "root" and the password is "1234", the connection string should be:

"Host=localhost;User ID=root;Password=1234"

For more details on connection options, visit [this page](https://mysqlconnector.net/connection-options/).