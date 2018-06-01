in Server Explorer:

User Name: C##LICENSING
Password: C4n2jyqvckra
Database Host Name: 129.154.73.23
Port Number: 1521
Database Service Name: ORCL.602999911.oraclecloud.internal

in Web.Config:
use the same settings as above but the sid=ORCL

Change TradingLicense.Data/LicenseContext.cs where --->  modelBuilder.HasDefaultSchema("C##LICENSING");