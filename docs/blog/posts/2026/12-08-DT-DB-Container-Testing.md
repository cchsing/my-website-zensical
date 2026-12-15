---
date: 
  created: 2026-12-08
  updated: 2026-12-09
authors:
  - justinchong
categories:
  - Tutorial
links:
  - Dynatrace/db-connection-check: https://github.com/Dynatrace/db-connection-check
  - Download the Microsoft Build of OpenJDK: https://learn.microsoft.com/en-us/java/openjdk/download
  - PostgreSQL JDBC Driver: https://jdbc.postgresql.org/download/
---

# Testing `Dynatrace/db-connection-check` with Database Container

This is to document the useful commands and step-by-step guide. The whole setup is in VSCode, PowerShell, and Docker Desktop to test the Dynatrace `db-connection-check` tool. 
<!-- more -->

## Getting the Image and Create Single DB Instance

```PowerShell
docker pull postgres
docker run -d `
  --name test-postgres `
  -e POSTGRES_PASSWORD=testpass `
  -e POSTGRES_DB=testdb `
  -p 5432:5432 `
  postgres
```

```PowerShell
docker pull mysql
docker run -d `
  --name test-mysql `
  -e MYSQL_ROOT_PASSWORD=root `
  -e MYSQL_DATABASE=testdb `
  -p 3306:3306 `
  mysql
```

## Setup the `Dynatrace/db-connection-check` Tool

Get the source code of the tool from GitHub, [Dynatrace/db-connection-check](https://github.com/Dynatrace/db-connection-check).

```PowerShell
git clone https://github.com/Dynatrace/db-connection-check.git
code .\db-connection-check
```

Build the tool with Java. Please ensure the OpenJDK is installed and it can be found on Microsoft website, [Download the Microsoft Build of OpenJDK](https://learn.microsoft.com/en-us/java/openjdk/download).

```PowerShell
cd .\db-connection-check
.\build.bat
```

```title="output"
db-connection-check
└───connectionTool
    │   Main.class
    │   
    ├───cmd
    │       ConfigArguments.class
    │       DetailsArgument.class
    │       HelpArgument.class
    │       
    ├───constants
    │       ConnectionConstant.class
    │       DriverPathProvider.class
    │       SSLConstant.class
    │       
    ├───endpoints
    │       DatabaseProvider.class
    │       DB2Endpoint.class
    │       DetailsProvider$1.class
    │       DetailsProvider.class
    │       HanaDBEndpoint.class
    │       IConnection.class
    │       MSQLEndpoint.class
    │       MySQLEndpoint.class
    │       OracleEndpoint.class
    │       PostgreSQLEndpoint.class
    │       SnowflakeEndpoint.class
    │       
    ├───exceptions
    │       DriverNotFoundException.class
    │       
    └───utills
            ConnectionMode.class
            DriverLoader$1.class
            DriverLoader.class
            LogSaver.class
            Verifier.class
```

## Test Run the Tool

Download the JDBC driver if ActiveGate is not being used for the testing, [PostgreSQL JDBC Driver](https://jdbc.postgresql.org/download/). Place the `.jar` file in `.\drivers\` directory. Execute the `run.bat` to test the connection. 

```PowerShell
.\run.bat details `
  -cs jdbc:postgresql://localhost:5432/testdb `
  -u postgres -p testpass -t 30 `
  -dp "D:\GitHub-Repositories\db-connection-check\drivers"
```

```title="output"
Host is reachable
Connection through JDBC successfull!
```

```PowerShell
.\run.bat details `
  -cs jdbc:mysql://localhost:3306/testdb `
  -u root -p root -t 30 `
  -dp "D:\GitHub-Repositories\db-connection-check\drivers"
```

## Run the Tool in Dynatrace ActiveGate

Transfer the whole directory with the compiled class into the ActiveGate server (Linux). 

```Bash
export PATH=/opt/dynatrace/gateway/jre/bin:$PATH # (1)!
```

1. To use the ActiveGate JRE to run the tool.

Run the tool without specifying the driver path. It will make use of the JDBC driver `.jar` file in the ActiveGate.

```Bash
./run.sh details \
  -cs jdbc:postgresql://localhost:5432/testdb \
  -u postgres -p testpass -t 30 
```

!!! tip
    There might be some line endings problem with the `./run.sh`. Fix with `sed -i 's/\r$//' ./run.sh`.