# PBI_M_Language_Automation_Multiple_Columns_Renaming

This is a M coding project, to standarizad and automate Power Query tranformations, when renaming m9ultiple columns is necessary in the ETL process. 

## Project Overview & Motivation

This project is based on a real problem faced.

A outsourcing company works with many different clients accross multiple sectors, as sales, hospitality and retail. 

Despite lot of the projects have almost the same struture, each campaign report can have the same subjecr questions written in different ways.

The company needs to standarizad the semantic model, by transforming columns names, targeting to have up to 90% of the PBI report buildings, once the final columns name will be allays the same and also the base measures will be aomatically calculate, once will be referencing the same columns. 
#### Focus M Function:

```sh
list.zip
```

## Project Main Steps

- STEP 1 - PREVIOUS – BUILD A DATABASE
- STEP 2 – LIST ALL REPOSITORY HEADERS
- STEP 3 – PBI REPORT AUTOMATION FROM DEFAULT HEADERS

## STEP 1 - PREVIOUS – BUILD A DATABASE

To reproduce the real company challenge, it was needed to created a database with fictitious data.

-	Create a Data Base with
o	 dimension tables:
Clients
Employees
Locations

o	fact tables:
batidos_costa_events
bomdia_nutri_events
-	The fact tables were created with the same structure, but with slight differences in the column’s names:

  <img width="253" height="400" alt="1_create_batidos_costa_events" src="https://github.com/user-attachments/assets/25478346-9f28-4dea-b5ba-dd843bf85cbd" />            <img width="253" height="400" alt="2_create_bomdia_nutri_events" src="https://github.com/user-attachments/assets/09574cf3-f687-47ed-bcbf-01d96898d794" />


        

Once created and populated de tables, it was possible to go to the step 2, create a M code, whith complete headers list that automatically refreshes the headers list, when new projects tables are added in the repository, in this case, a sharepoint.


## 2. Data Sources

Description of the datasets used.

Links to public sources or details on how to obtain the data.

Data licenses and restrictions.

- xlsx. file <> 
- list headers builded automatically from all files from a Sharepoint <repository>

## 3.  Analysis / Methodology

Summary of techniques used (e.g., EDA, statistical models, ML pipelines).

Key decisions and reasoning.

## 4. Results & Visualizations

Main findings.
Plots, charts, or dashboards.
Key metrics.




