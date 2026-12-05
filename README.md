# Develop data-driven applications by using Microsoft Azure SQL Database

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
3. `` +  Add ``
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


