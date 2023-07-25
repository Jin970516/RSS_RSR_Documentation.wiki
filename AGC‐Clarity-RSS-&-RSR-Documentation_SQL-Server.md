# How We Create AGC RSS & RSR Tables - SQL Server Documentation
## Description

_In this **developer-oriented** documentation,  we will drilled down deep into all the technical details like tables and fields, and all the functions and procedures, to show how we extract the original data from JWS and SF, then do the customer roll up to the customer Level, finally showing our RSS & RSR tables._

_You can use it as a data dictionary, a collection of plain English definitions of all the stuff in front of you on the SQL Server page right now: We would have a separate section for each key database, table, function, procedure and trigger._

## Searching Indexes
1. [How to Get into the SQL Server Page?](#How-to-Get-into-the-SQL-Server-Page?)
2. [Server](#server)
2. [Database](#database)



## How to Get into the SQL Server Page?

_1. In order to enforce data security, you **CANNOT** access the database directly. You must check all the database and tables via a remote access product called **Bomgar**:_
_https://access.ashgrove.com/console, where you will need the Username and Password._

![image](https://github.com/Jin970516/RSS_RSR_Documentation/blob/main/UsernamePasswordBomgar.png)


_2. If you haven't have a Username and Password yet, please find the help from Jon. Click the link and contact Jon:_
[jon@theclarityteam.net](mailto:jon@theclarityteam.net)

_3. The log-in process may need authentication. If you need access, please set up your authentication methods, get your device prepared and receive the 6-digit verification code._

_4. After you input the Username and Password and finish the authentication, you can see the SQL Server user interface page._

_5. When you enter the Bomgar page, find Server AGJWSSFIDB01 from the database list and double click it, then click "Yes"._

_6.Once you get to that machine, you log in as a windows domain account. Input the password, then you'll see the SQL Server page._


## Server
_It's important to introduce an overview of the environment._ _All databases and tables will be reserved on the server: AGJWSSFIDB01\JWSAPEX._



## Database

Here we focus on the 2 databases: JWS data 1, which is where the data comes from, and SF datapro, which is where the data goes to. 

### JwsData Database

#### Description
Let's start with JWS Data One, because that's where everything starts. We just think of that as the source database. That's what the database comes from. In reality, JWS Data One is a replica of the real GWAS data one that is maintained by SQL Server asynchronous replication. So it's from a few seconds to a few minutes behind the real thing.That's because no one is allowed.  The JWS application is a third party application and no one is allowed to alter their database in any way.So we're going to copy in JWS  one of the real data within a minute or two of it actually happening.

#### Tables

##### ABC_Table
###### Introduction
###### Columns
| Information type | Description |
--- | ---
| Concept | Use it to provide conceptual information, answering the question "What is this?" |
| Task | Use it to provide instructional information, answering the question "How to do this?" |
| Reference | Use it to provide additional information, such as a table with reference values, or additional information |

| col1 | col2 | col3 |
--- | --- | ---
| col1 text | col2 text | col3 text |




column's names; data type; explanation; primary key;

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




Columns
