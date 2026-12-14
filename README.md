# IC-8078 — Data Warehouses and OLAP Processing

<p align="center">
  <img alt="SQL Server" src="https://img.shields.io/badge/-SQL%20Server-CC2927?style=plastic">
  <img alt="SSIS" src="https://img.shields.io/badge/-SSIS-CC2927?style=plastic">
  <img alt="SSAS" src="https://img.shields.io/badge/-SSAS-CC2927?style=plastic">
  <img alt="Power BI" src="https://img.shields.io/badge/-Power%20BI-F2C811?style=plastic">
  <a href="LICENSE"><img alt="License GPL-3.0" src="https://img.shields.io/github/license/tonys183/IC-8078-OLAP-Proyectos?style=plastic&label=License&logo=opensourceinitiative&logoColor=white"></a>
</p>

<p align="center">
  <a href="#project-i-data-warehouse-design">Project I</a> · <a href="#project-ii-etl-processes-and-incremental-loads">Project II</a> · <a href="#project-iii-olap-cube-and-dashboards">Project III</a>
</p>

Projects from the Data Warehouses and OLAP Processing course (IC-8078), centered on a business intelligence solution for a bookstore. The three assignments cover designing the data warehouse, populating it through ETL processes, and building a cube with visualizations to support decision-making.

## Project I (Data warehouse design)

The project was to design a data warehouse based on the analytical needs of a business. In this case, the basis was a bookstore that sells books, supplies, and services, with the aim of organizing information about its operations to query sales and study business performance from different perspectives.

A transactional database was defined in SQL Server with customers, items, orders and order details, as well as information specific to books, such as authors, publishers, and genres. A multidimensional model was proposed based on that structure, identifying dimensions, hierarchies, and measures that could turn operational records into information useful for analysis.

## Project II (ETL processes and incremental loads)

The project was to populate the data warehouse designed in the first assignment through an extract, transform, and load (ETL) process. The proposal had to move data from the transactional system to the analytical model and add new records through incremental loads, avoiding a full reload on each run.

The solution uses SQL Server Integration Services (SSIS) with packages developed in Visual Studio. Change Data Capture (CDC) was configured in the source database, and staging tables were created to receive the records. The flow was divided into an extraction stage that sends data to staging and a transformation and loading stage that sends it to the dimensions and the fact table, which brings together quantities, amounts, costs, and profits for sales analysis.

## Project III (OLAP cube and dashboards)

The project was to use the data warehouse from the earlier assignments to build a multidimensional cube and present business indicators through dashboards. The objective was to make the bookstore's results easier to explore and answer analytical questions using different dimensions and levels of detail.

A SQL Server Analysis Services (SSAS) project was developed with a cube and customer, item, and time dimensions. The repository includes a Power BI dashboard and an Excel file for querying and visualizing the data, completing the path from transactional records to the presentation of information for decision-making.
