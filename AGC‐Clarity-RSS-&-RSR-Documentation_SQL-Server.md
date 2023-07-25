# How We Create AGC RSS & RSR Tables - SQL Server Documentation
## Description

_In this **developer-oriented** documentation,  we will drilled down deep into **all the technical details like tables, fields, functions, procedures and triggers**, to show how we extract the original data from JWS and SF databases, then do the customer roll up to the customer Level, finally showing our RSS & RSR tables._

_You can use it as a data dictionary, a collection of plain English definitions and explanations of all the stuff in front of you on the SQL Server page right now: We would have a separate section for each key database, table (and its columns）, function, procedure and trigger._

## Searching Indexes
1. [How to Get into the SQL Server Page?](#How-to-Get-into-the-SQL-Server-Page?)
2. [Server](#server)
3. [Database](#database)
4. [JwsData1 Database](#jwsdata1-database)
5. [SFDataProd Database](#sfdataprod-database)



## How to Get into the SQL Server Page?

_1. In order to enforce data security, you **CANNOT** access the database directly. You must check all the database and tables via a remote access product called **Bomgar**:_
_https://access.ashgrove.com/console, where you will need the Username and Password._

![image](https://github.com/Jin970516/RSS_RSR_Documentation/blob/main/UsernamePasswordBomgar.png)

_2. If you haven't have a Username and Password yet, please ask **Jon** for help. Click the link to contact Jon:_
[jon@theclarityteam.net](mailto:jon@theclarityteam.net)

_3. The log-in process may need **authentication**. If you need access, please set up your authentication methods, get your device prepared and receive the 6-digit verification code._

_4. After you input the **Username** and **Password** and finish the authentication, you can see the Bomgar user interface page._

_5. When you enter the Bomgar page, find _**Server AGJWSSFIDB01**_ from the database list and double click it, then click **"Yes"**._
![image](https://github.com/Jin970516/RSS_RSR_Documentation/blob/main/ChooseServer.png)
![image](https://github.com/Jin970516/RSS_RSR_Documentation/blob/main/ClickYes.png)

_6.Once you get to that machine, you log in as a windows domain account. Input the password, then you'll see the SQL Server page._


![image](https://github.com/Jin970516/RSS_RSR_Documentation/blob/main/Windows.png)
![image](https://github.com/Jin970516/RSS_RSR_Documentation/blob/main/DataBaseFirstPage.png)


## Server
_It's necessary to introduce an overview of the environment._ _All databases and tables will be reserved on the server: **AGJWSSFIDB01\JWSAPEX**._



## Database

_Here we focus on the 2 databases: **JwsData1**, which is where the data comes from, and **SFDataPro**, which is where the data goes to._ 

### JwsData1 Database

#### Description
_Let's start with JwsData1, because that's where everything starts as the source database.JwsData1 here is a replica of the real JWSdata1 that is maintained by SQL Server asynchronous replication. So it's from a few seconds to a few minutes behind the real thing. The JWS application is a third party application and no one is allowed to alter their database in any way.So we're going to copy the real data within a minute or two of it actually happening._


#### Tables

##### Searching Indexes
1. [dbo.SF_Holiday Table](#dbosf_holiday-table)
2. [tablename](#server)



##### dbo.SF_Holiday Table
###### Introduction

_The company holidays for the current year and next year._

###### Columns


| Column Name | Data Type | Primary Key | Explanation |
--- | --- | ---| ---
| Holiday Date | Date  | √  |    |
| Date | Date |    |    |
| Name | nvarchar(100)  |    |    |

###### Important Notes

_There are some rules about holidays. For example, if a holiday falls on a Saturday or Sunday, they move it. So if Christmas Day falls on a Saturday, they would have the holiday on the previous Friday._


#### Functions
##### table value functions
##### scalar value functions

#### Stored Procedures
##### A Procedures
##### B Procedures

#### Triggers
##### A Triggers
##### B Triggers


### SFDataProd Database

