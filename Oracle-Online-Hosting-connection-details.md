in Server Explorer:

User Name: C##LICENSING
Password: C4n2jyqvckra
Database Host Name: 172.107.174.115
Port Number: 1521
Data Source: SampleDataSource

in Web.Config:
use the same settings as above but the sid=ORCL

Change TradingLicense.Data/LicenseContext.cs where --->  modelBuilder.HasDefaultSchema("C##LICENSING");