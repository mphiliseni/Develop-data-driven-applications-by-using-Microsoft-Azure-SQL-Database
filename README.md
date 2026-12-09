 Pass Microsoft Applied Skills: Develop data-driven applications by using Microsoft Azure SQL Database

<img width="1058" height="629" alt="Screenshot 2026-12-02 at 22 55 24" src="https://github.com/user-attachments/assets/bd6f5faf-4078-4014-8223-69b3dd1bc516" />

Credentials: https://learn.microsoft.com/en-gb/credentials/applied-skills/develop-data-driven-applications-by-using-microsoft-azure-sql-database/

## Instructions to develop PoC database 

| Setting | Required value |
| --- | --- |
| Database name | `db1` |
| SQL Server name | `server1-67622386` |
| Region | East US |
| Microsoft Entra admin | `User1-67622386` |
| Authentication | SQL + Microsoft Entra |
| SQL Admin username | `sqladmin` |
| SQL Admin password | `Pa55w.rd`|
| Service tier | Standard S0 |
| Backup redundancy | Locally-redundant (LRS) |
| Connectivity | Public endpoint |

## Step 1.1 — Open Azure SQL Database creation

<img width="1916" height="933" alt="XvJDVJFDStoZ4PdIrsTCVNmYpEi94QszqYpwSGe9B_tyrz_onP89u_papOnjlyZhyR4LjhsIIskHlh7hiEKYg7eJuJRUC2jw2BaajSbcUyq_7vPDvJwzR5T42cNQG8PkeKi6mfrM7z8H6obtstTe-vjTxKye6gMCMTNDoULWBjeadctbqRPKQwmGHN6o0gX3" src="https://github.com/user-attachments/assets/51d1b176-f400-41f4-9abd-1dd25ab1ac1c" />




1. Open the `Azure Portal`.
2. Sign in to your Azure lab account.
3. In the search bar at the top, type `SQL databases`.
4. Click `SQL databases`.
5. Click + Create.
6. Select SQL database.
   
You should now be on the Create SQL Database configuration page.


## Step 1.2 — Configure the Basics tab

Under Project details:
- Subscription: Select your lab subscription.
- Resource group: Select the existing lab resource group (`RG1`).
- Under Database details:


| Field |  value |
| --- | --- |
| Database name | `db1` |
| Server  | `Click Create new` |

## Create the SQL Server
On the server creation window, configure:


| Field |  value |
| --- | --- |
| Database name | `db1` |
| SQL Server name | `server1-67622386` |
| Region | East US |
| Microsoft Entra admin | `User1-67622386` |
| Authentication | SQL + Microsoft Entra |
| Server admin login | `sqladmin` |
| Password | `Pa55w.rd`|
| Confirm password | `Pa55w.rd`|
| Service tier | Standard S0 |
| Backup redundancy | Locally-redundant (LRS) |
| Connectivity | Public endpoint |

Click `` OK `` or Save to finish creating the server configuration, then return to the database creation screen.


## Step 1.3 — Configure compute and storage
Find Compute + storage or click Configure database.

<img width="1136" height="706" alt="Ce5PCiz2ZVz7eIODGJtUTcxkYB9BnQ0htMYPoj-uDb7gnxLhdbke2Kpdx1wF8lsEBwHt1KRKdGC9ExkqIsPnjbMvwOZUDB7N1oG23eEKrR_DgvOQu2UssR0R3M3ZN3QO2Qgn0OAdMyLPWGX2Yw4bUegUtpdpf6y2uoGdt7jPJCo64li6U3VkBldGozwv1WbZ" src="https://github.com/user-attachments/assets/e03b4427-8aba-4601-9576-d952b687fbcf" />

Configure the database:
1. Select the DTU purchasing model, if available.
2. Choose the Standard service tier.
3. Select S0 (10 DTUs).


| Target configuration |  |
| --- | --- |
| Tier | `Standard` |
| SKU | `0` |
| DTUs | `10 DTUs` |

Click ``Apply `` to save your compute settings.

## Step 1.4 — Configure backup storage redundancy
Find the Backup storage redundancy section.

Select:
``` Locally-redundant backup storage (LRS) ```

## Step 1.5 — Configure networking
On the Networking tab, configure:

| Setting |  Selection |
| --- | --- |
| Connectivity method | `Public endpoint` |
| Allow Azure services and resources to access this server | `Yes` |
| Add current client IP address | `Yes` |

<img width="741" height="629" alt="2ejqLA2NJ5ORsnn914wIRyZGpzzTVNQO6o2Ml_bhOAaGq4c6KqntnFgURLmbm2MUnxHxR3QAYw4yfpfi-O2hzKG_zZuN2l-wf2gI3eioGGsy11GesBNSSKXHPZINZ5JwbIU42EqE2t7Uo7LgflDCAQqMv5L0pUOjxh-_mP4AjLWhb6WwMup53XeSuXlP_jn7" src="https://github.com/user-attachments/assets/25be588a-c14c-4475-9de3-3a7f4cc62c1d" />

## Enable the system-assigned managed identity
- On the tab menu, find Security.
- Change Status to ``ON``.
- Click ``Apply``.
  
<img width="999" height="565" alt="igo-NcCdX3FKiG8KGeZhcxW3SoastqYZYp61jyBBeY2uhysszm4UBJnoriGsj80mciTxSUSGHkdFiLk7Esy1QrBc_DtlbQzyxXYXDJyt78hti2uxz3tHqETq7g9sz2yW6giEU6iHL8qvDUKqmt4JS_aywmhS8BgUjbnOeWoa5gI" src="https://github.com/user-attachments/assets/6ff66899-47db-4a9f-9a22-520c15dfca19" />

## Step 4 — Load AdventureWorksLT sample data
- Go to your Azure SQL Database db1.
- Open the database Overview page.
- Find Settings or Configure.
- Look for Sample data or Load sample data.
- Select ``Apply`` AdventureWorksLT
- Start the loading process and wait for it to finish.

<img width="999" height="685" alt="AO8uUY1YmKtz_E1UyP-lc3hIxsxFYC7Oy1_rMmLaGWW60GwkhfCa9CzQU_z3qynFXqE4e9hULs1Muc1znbUcop6gxCCIbSU3FSHTjHw10fMOEfoDX1M-MiqalhWIy-LBwpj6-H63eEjoRgdy2-Vdq_gJynusySCOVhzhLR2UfVJZwjdte5ppMgVQSwkC_fC_" src="https://github.com/user-attachments/assets/f29c9c25-911e-47bf-822b-84c761d92e6e" />

## Step 5 — Configure the secondary server

## Add  replica
1. Return to the primary database db1.
2. Open Data management → Replicas.
3.  `+ Add `
4. Configure replica as required

| Setting  | Required value  |
| --- | --- |
| Database name | `db1` |
| Server | `server2-67622386` |
| Region | `West US 2` |
| Service tier | `Standard` |
| Compute size| `S0` |
| Backup redundancy| `LRS` |

## Review and create
1. Click Review + create.
2. Check the server name.
3. Check the region is West US 2.
4. Check the database is db1.
5. Click Create.


## Step 6 — Create the Azure SQL Database Project in Visual Studio Code

| Setting  | Required value  |
| --- | --- |
| Project name | `DatabaseProjectdb1` |
| Project location | `C:\DatabaseProjectdb1` |
| Project format | `SDK-style` |
| Database connection | Azure SQL `db1` |
| Schema| `SalesLT` |
| Stored procedure| `usp_ProductCategory` |
| Deployment target| `db1` |

## Step 6.1 — Open Visual Studio Code
On your Windows lab machine:
1. Open Visual Studio Code.
2. Click the Extensions icon on the left (four squares).
3. Search for: ``SQL Server (mssql)`` (verify and make sure installed)
   
<img width="347" height="355" alt="DGswEShBlYKT2ZQNpnUcencdaz5VN6PSbrjQ1EAPgzr-tXqt-wPfo4DVfNDXfciZwzjD2dtCsJGw0sQxBCHPCFYLEamuSrvqOBbLFIqVJcTYvBVg18IU1J0R3uQc6vNjGJ-uEm32eXkRWkwD0hgi-WV9EgYVREbBWvZTo3ewqPfyrtYwBjDTWhwJWx4dwsfv" src="https://github.com/user-attachments/assets/5f8eb4ec-4c08-468d-a5a4-9166de2a865b" />


## Step 6.2 — Connect Visual Studio Code to Azure SQL
We need to connect to the database you created earlier.
1. Press Ctrl + Shift + P.
2. Type:
MS SQL: Connect
3. Select MS SQL: Connect.
4. Choose Add Connection if you don't already have a connection.
Enter the following:

| Connection setting  |  value  |
| --- | --- |
| Server name | `server1-67622386.database.windows.net` |
| Authentication type | `Microsoft Entra` |
| Project format | `SDK-style` |
| Database |  `db1` |
| Encrypt| `Mandatory` |
| Trust server certificate| `False` |

<img width="1610" height="860" alt="zjiIfJOjo9G0v9IvEo8tcqoJ_v0Ky9v1NuEl6UhcqF7PTWhvo_dEL7tyEBC_BW5hazwkBXpsPeII0wukUBSDurEUrf8yZpLm1PK7vD2CE0g-ch2UkurE7xYpKoxtkJsz-38_F1CarbH0_nO7-mjZPmiDAls-Elij8YgOvPRtho0" src="https://github.com/user-attachments/assets/4f8ded6d-e8e9-48b0-8717-0ee819f2a554" />

After connecting, open the Connections view and expand your server. You should see the db1 database.

## Step 6.3 — Create the database project from db1

1. Open the Connections view in Visual Studio Code.
2. Expand server1-67622386.database.windows.net.
3. Expand Databases.
4. Find db1.
5. Right-click db1.
6. Select Create Project from Database.

A configuration window will appear.

|  Field  |  value  |
| --- | --- |
| Project name | `DatabaseProjectdb1` |
| Project location | `C:\` |
| Folder structure | `Schema / Object Type` |

7. Click Create.
8. If asked whether to create an SDK-style project, select ``Yes``.

## Step 6.4 — Create the stored procedure
Inside your project:
1. Open the Database Projects view.
2. Expand DatabaseProjectdb1.
3. Find the SalesLT schema.
4. Right-click and create Stored Procedures folder.
5. add  file: ``usp_ProductCategory.sql``
6. type the following: SQL Procedure


         CREATE PROCEDURE [SalesLT].[usp_ProductCategory]
         AS
         BEGIN
             SET NOCOUNT ON;

             SELECT
                 p.ProductID,
                 p.Name AS ProductName,
                 p.ProductNumber,
                 pc.Name AS ProductCategory
             FROM SalesLT.Product AS p
             INNER JOIN SalesLT.ProductCategory AS pc
                 ON p.ProductCategoryID = pc.ProductCategoryID;
         END;

## Step 6.5 — Build the database project
1. Open Database Projects.
2. Right-click DatabaseProjectdb1.
3. Select Build.
4. Wait for the build process.


Expected: ``Build succeeded``.

## Step 6.6 — Publish to Azure SQL

After a successful build:
1. Right-click DatabaseProjectdb1.
2. Select Publish.
3. Choose Azure SQL as the target.
4. Select your existing connection.
5. Select database db1.
6. Review the deployment options.
7. Click Publish.

<img width="800" height="520" alt="AWrPPViONl8wmwyvanQDikOJx1P654HD8hqa_yvW-2jnxbXwVeoZpcZI895mNQkr_ygeBbcxq2aIWCwGZnmoHmF6KqsSLmKXTJ2giqV5nNlskxg_d0kaj2x2yXhD5ryhtfwDGRAXvlo526Hd0YbEqtxLt74UuFF2FDCn4xW4vkv5tu8QfiVRa3OxWINIBKpg" src="https://github.com/user-attachments/assets/215f6bbb-2658-41e4-9979-1654b4960266" />


## Expose data by using an API 

## Step 1 – What you need to configure
1. Initialize a new Data API Builder configuration file.
2. Add the usp_ProductCategory stored procedure.
3. Name the API entity ProductCategory.
4. Connect to Azure SQL Database and retrieve the JSON response.

## Step 2 – Open the VS Code terminal
1. Open your existing project in VS Code.
2. Select Terminal → New Terminal.
3. Make sure the terminal is inside your project folder.
4. Run:

       dab --version

and Run:

     dab init --database-type mssql --host-mode Development --connection-string "Server=tcp:server1- 67622386.database.windows.net,1433;Database=db1;User ID=YOUR_SQL_LOGIN;Password=YOUR_SQL_PASSWORD;Trusted_Connection=False;Encrypt=True;"

Replace YOUR_SQL_LOGIN and YOUR_SQL_PASSWORD with your lab credentials.

This creates dab-config.json in your current folder.

## Step 4 – Add the stored procedure

Once your configuration file exists, run:
        
        dab add ProductCategory --source dbo.usp_ProductCategory --source.type stored-procedure --permissions "anonymous:execute" --rest.methods GET


## Step 6 – Validate your configuration

In the VS Code terminal, execute:          
          
          dab validate

##  Step 7 - Open
``` dab-config.json```

and search for ``dbo.usp_ProductCategory `` and updated to ``SalesLT.usp_ProductCategory``

``` Save ``` and Run:
      
      dab start
      
 Wait for the runtime to start successfully.

 ## Step 8 – Test your API
1. Open Microsoft Edge or Chrome.
2. Enter this URL:
   ``` http://localhost:5000/api/ProductCategory```

## Step 9 – Save the JSON file
Once the API returns the JSON response:
1. Press Ctrl + S in your browser.
2. Choose your Downloads folder.
3. Set the filename to:
   ``` ProductCategory.json ```
Save to `` download `` folder 

## Import data by using an external REST endpoint

## Step 1: Grant Storage Blob Data Reader

In Azure Portal:

Open Storage Account
`` sa67622386 ``
Click:
``Access Control (IAM)``

Add Role Assignment

Select:

``Storage Blob Data Reader``

Assign Access To

``Managed Identity``

Select Member


Choose:

``server1-67622386``


``final``

<img width="1130" height="465" alt="Screenshot 2026-12-08 at 21 35 56" src="https://github.com/user-attachments/assets/da15e537-0692-4f39-8e2b-b595866ec97d" />


## Step 2: Connect to Azure SQL Database

Open:
``Query Editor``

## Step 3: Create Database Scoped Credential

Run:
``SQL``

    CREATE DATABASE SCOPED CREDENTIAL [https://sa67622386.blob.core.windows.net]
    WITH IDENTITY = 'Managed Identity';
    GO

## Step 4: Create Stored Procedure
``Edit usp_ProductCategory.sql``
Run:
``SQL``

    CREATE OR ALTER PROCEDURE dbo.usp_ImportInsert
    AS
    BEGIN

    DECLARE @response NVARCHAR(MAX);

    EXEC sp_invoke_external_rest_endpoint
        @url = 'https://sa67622386.blob.core.windows.net/blob1/ProductCategory.json',
        @credential = [https://sa67622386.blob.core.windows.net],
        @response = @response OUTPUT;

    INSERT INTO SalesLT.ProductCategory
    (
        ParentProductCategoryID,
        Name,
        ModifiedDate
    )
    SELECT
        ParentProductCategoryID,
        Name,
        ModifiedDate
    FROM OPENJSON(@response)
    WITH
    (
        ParentProductCategoryID INT,
        Name NVARCHAR(50),
        ModifiedDate DATETIME2
    );

    END;
    GO

 ## Step 5: Execute Procedure

Run:

``SQL``

    EXEC dbo.usp_ImportInsert;
    GO

 ## Step 6: Verify Data
    SELECT *
    FROM SalesLT.ProductCategory;

  OR 

    SELECT TOP 20 *
    FROM SalesLT.ProductCategory
    ORDER BY ProductCategoryID DESC;

 ## Export data by using an Azure Function


 ## Step 1: Enable Change Tracking on the Database
 open ``db1`` on azure portal
 New query:

 Run:

    SELECT is_change_tracking_on
    FROM sys.databases
    WHERE name = 'db1';

Expected result:
```1```

## Step 2: Enable Change Tracking on SalesOrderDetail

    ALTER TABLE SalesLT.SalesOrderDetail
    ENABLE CHANGE_TRACKING
    WITH (TRACK_COLUMNS_UPDATED = ON);
    GO


Verify:

    SELECT *
    FROM sys.change_tracking_tables;

## Step 3: Get the SQL Database Connection String

In Azure Portal:

Navigate

         SQL databases
             → db1
                 → Connection strings

## Step 4: Add the Connection String to Function App

Navigate:

     Function App
        → fn1-67622386
            → Environment variables

Select:

    Application settings

Add:

	 
|  Name  |  value  |
| --- | --- |
| SqlConnectionString| `(db1 connection string)` |


Click:

 ``Apply``


Then:

``Save``


## Step 5: Open the Function Code

Open:

	C:\Function\SQLTriggerFunction.cs


Locate around line 34.

You should find something similar:

 C#

	[SqlTrigger("[dbo].[TableName]", ConnectionStringSetting = "SqlConnectionString")]


Step 6: Modify the SQL Trigger

Update the attribute to point to the required table:

	[SqlTrigger("[SalesLT].[SalesOrderDetail]",
	ConnectionStringSetting = "SqlConnectionString")]


```Save``` the file.


## Step 7: Build the Function

Open terminal in:

	C:\Function

Run:

	dotnet build

## Step 8: Publish the Function

Run:

	func azure functionapp publish fn1-67622386
	

Expected message:

		Deployment successful


## Step 9: Validate the Trigger

Connect to db1 and execute:

		INSERT INTO [SalesLT].[SalesOrderDetail]
		(
		    [SalesOrderID],
		    [OrderQty],
		    [ProductID],
		    [UnitPrice],
		    [UnitPriceDiscount],
		    [rowguid],
		    [ModifiedDate]
		)
		VALUES
		(
		    71774,
		    7,
		    836,
		    99.99,
		    0.00,
		    NEWID(),
		    GETDATE()
		);
		GO

## Step 10: Verify Function Execution

Navigate to:

		Function App
   		 → fn1-67622386
      		  → Monitor


## Step 11: Verify the Output File

Navigate:

	Storage Accounts
    → sa67622386
        → Containers
            → blob1


Look for:

	test.txt
			
