Welcome to MAISED wiki, a time series wallet to manage your reporting data!

## Abstract
A pure time series version of data warehouse/transactional data would allow agile, compact and robust reporting infrastructures without going through a data warehouse for every report. Data warehouses provide a powerful solution but the main benefits are lost if additional data is required or data definitions do not match the business definitions.

We propose a solution to single version of truth problem using time series data model and SQL based engine to process data from a variety of sources and row files.

Time series sharing the same rigid data model can be combined in one chart/dashboard or shared across internal and external reporting infrastructures. Data for each time serie can be processed in absolute independent manner, enabling scalable data integration and high performance. Data processing is realized by generic parameters enabling business users to manage data processing in many daily scenarios, releasing ICT staff from small routine changes. Independent time series enable high degree of reporting richness, agileness, legacy, consistency, robustness, authorisation and performance. 

## Foreword 

Data management for corporate reports seems to be a straightforward path: we develop a data warehouse and we use it to feed data in all the reports. In practice this turn out to be a complex process which can be full of incidents and frustrations: change management, performance management, data consistency, changing business requirements can increasingly consume a great portion of your staff. While we would never attempt to design a car that serves both a transport company and a celebrity, yet we aim to feed all the reports with a single approach. Within a reporting infrastructure, we treat all reports technically similar. In practice however, some reports are used daily and have a high load while other reports can be used once a year or even just once. Some reports carry details from a single operational source while other reports such as monthly closure reports, span many systems and carry many related information from different sources such as FTEs, forecasts, ratios, indicators, last year performance. If you start recognizing different categories of reports, you may notice conflicting needs. Does your warehouse surve all the reporting needs equally well? Data warehouse concept is a time proven approach. It is challenging to go back to the basics in order to spot strong and weak sides of data warehouse as a part of information strategy in the modern context. Last years trends such as digitalization, multi skilled planning, working from home, data driven daily meetings, working agile, cloud adoption, adoption of analytics, scarcity of resources and more, may challenge the organizations to diversify its information strategies and reporting strategies in particular. 

The major motivation for starting MAIS open source project was a successful practical implementation of a complementary approach to corporate reporting. By gathering user feedback from forecasters and business users we assessed its practical business values. During 7 years of continuous development and evaluation, we observed less and less incidents, we could collaborate in a more agile manner and better react to business changes, we could increase frequencies of data updates. We could integrate more business data including forecasts that otherwise had little or no ICT support. Eventually we migrated MAIS based and rather complex reporting environment from SSAS/EXCEL rails to PowerBI and Azure SQL database in less than 2 month. This would not be so special if we did not hear stories about data management projects that failed, runned out of time and budget. In many situations we observed that the business users had access to operational data, excessively available reporting tools, well written data warehouse documentation, page of definitions, highly skilled available ICT staff. Yet, something essential was missing. Essential business information was not ready available, names did not match the way operation were planning and working. Most of information still required search, multiple selection, filtering steps. Reporting software requires data to come from the same source in order to be placed on one chart/table. We could not easily match what and how we wanted to present information with an out of the box straightforward procedure. We constantly had various dilemmas. Making a report was not an issue. Creating a robust, scalable reporting environment combining data warehouse sources with keyless sources in single reports and combining actual information with forecasts was a challenge.

I think MAIS filled the gap well. It was challenging to develop something generic, scalable, suitable for the business and performing at the same time. This would not be possible without a great collaboration with the business and ICT. A unique situation of developing at the business side for the business gave us incredible insights. We are so thankful to all business users involved for their patience, feedback and positive energy. We think many reporting teams may benefit from our experience and a generic, scalable approach. MAIS makes the life of planners, forecasters, reporting teams members and operational managers so much easier. We will continue spending a great portion of our time on further development and support of new MAIS community members. New modules and fixes will serve all the members, making them more successful and making their reports more rich, analytical, beautiful.    

We could jump to a technical details of MAIS, but we would like to spend everyone's time by giving a business introduction on a reporting situation which benefits from MAIS the most. In case you recognize it and it makes sense to you, please consider following our project, installing MAIS and contacting us for any questions or support. After all, the proof of pudding is in the eating.

Maxim Ivashkov - developer and founder of MAIS.


## Introduction for the business/managers

Operational businesses/departments such as contact centers, logistical centers or mass-project organizations, - are demand driven. Their main strategy aims to keep good match between the resources and changing work demand by optimizing schedules, daily planning, adjusting the work breakdown structure. Work structures became multi skilled and organized in matrix. Workflows may involve different teams or even business units. A proper resource management strategy can save a significant portion of operational costs next to other benefits. A well balanced staff/work ratio contributes to a less stressful environment, beter daily business decisions, more efficient meetings, higher NPS scores, self marketing due to better accessibility and planning precision. A better planning process enables higher workflow quality and increases profitability. 

Capacity planning and workforce management (WFM) became data driven and highly dependent on both quality of operational data and ability of forecast to plan the future work demand. Data availability largely depends on planning and reporting teams which often combine these tasks. These teams support business operations and all other business units playing an important role in capacity management. 

As a member of a planning and reporting team you may have noticed that combined data from all management reports is just a tiny portion of a corporate data warehouse data. This disproportion happens because the reporting data is A) business is managed by few indicators, B) data is is time aggregated and C) transaction details are left out. On the other hand, reports are far from just plug and play the warehouse data. Corporate reports require private analytical/aggregation software, custom calculations, filtering, adjustments and often manual copy paste/file management steps. Partially this happens because operational data is mostly product/transaction driven. Transactions carry data details which may or may not match the business definitions and/or the breakdown structure of resources required to produce those transactions. Reporting teams are pushed to compensate all shortcoming of data at the reporting side, They spend efforts to select, filter, modify, aggregate and visualise data. Their results do become "locked" at the report level or data model levels. Reporting software often features proprietary syntax/data technology which mixes data, representation and proprietary syntax. This makes ease of central definitions, calculations, scaling, logic and data consistency challenging. By partially shifting critical business knowledge to the reporting side, the businesses limit abilities to:

* centralize definitions, make changes quick and consistent
* centralize custom row data sources such as forecasts
* freeze and audit data
* work with different data hierarchies 
* easily switch/combine reporting solutions, 
* benefit from cloud technologies, 
* apply analytics at scale,
* store, share and reuse reporting data, 
* mitigate risks of staff departure or four eyes principles.

Reporting teams are concerned with a fast growing amount and variety of data, while the single version of truth principle must be hold across many departments at all times - finance, operations, sales, marketing. Important business decisions require different reports to be combined together. Definitions changes, data structure changes, third party software changes, business configuration changes turn data consistency into a challenging task. The data processing cycles (ETL) partially addresses these concerns. Nevertheless, corporate data warehouses focus primarily on data details as they are designed to store as much business related data as possible for any potential ad hoc analysis. Such solutions carry large volumes and complex interdependencies, thereof requiring highly skilled ICT staff. This bias of reporting data on ICT side limits business participation and requires reporting teams go though complex ad hoc process on the reporting side , again and again and again.  

For some organisations it can be beneficial to have an extra reporting strategy and separate reporting data concerns from the data warehouse concerns. Consider that your major management/corporate reports may pull data not from a warehouse directly but from a second layer data solution. As reports carry low volume of data by itself, it should be possible to develop such a solution very light weight, consisting of only distilled and ready to plug and play data. At least in theory. Such reporting data wallet can be made less dependent on the operational data definitions and be driven by business/planning/capacity management definitions, enabling the plug and play principle. As most of the transaction details can be left out, the data can be managed in a more agile manner, be processed and shared at better speed/frequency, contributing to sharing, performance, cloud usage and eventually saving the energy. 

In fact, such an example of practical separation of reporting data from operational data is well known to the accountants. By consolidating financial transactions into a system of accounts, the operational data becomes well defined/named, compact, consistent. Would you consider to ask an accountant to compile a quarterly financial report not from a financial system but from a data warehouse directly? Well, good luck with that! If a proper operations management can save at least just as much money as proper financial management, can operations benefit from following, at least partially, the accounting principles and reporting standards? Are not we matching work/staff similar to debit/credit? For some, it can be an opening for powerful reporting strategy changes and for some it may not be applicable, but if all the above speaks to you and makes at least some sense, please prepare to dive into more technical details. 

## MAIS  
MAIS is a practical implementation of the idea of a reporting data wallet. MAIS supports daily routing reporting tasks requiring less or no ICT involvement. It allows you to structure/search all your reporting configuration using [activities], [forecasts] and underlying time series. MAIS can take care of all data processing of data into time series format from other SQL tables/views or from any row/excel data. 

MAIS features:

A) a fixed structure based on two time series tables for storing numeric data, 
B) generic SQL stored procedures for data import, analytics, forecasting,
C) two common dimensions for data management and slicing within the reports. 

MAIS is 100% SQL. SQL is the most popular data language. SQL can be a challenging syntax for business users. MAIS requires basic knowledge of expressions syntax in order to configure data import parameters.   
MAISED is a WEB/Mobile app build on top of MAIS framework interfacing with a particular MAIS installation of MAIS shared installation. 

* data is used in the planning cycle and requires forecast, YTM or parallel period calculations
* data is involved in official reports such that additional legacy like requirement apply (freezing data, storing long history of data etc)
* data comes from ICT unmanaged sources such as Excel files or data obtained from third party software via reporting functionalities 

. This enables to build generic data interfaces, algorithms and GUI, suitable for the business needs. Reporting teams get a large autonomy to handle routing business changes, centralize expressions syntax, logic and any custom business data within MAIS framework. ICT teams enable the business with technology to integrate any row data in a structure manner and become less involved in the last mile home phenomena - handling business definitions which are routinely changing. 

MAIS data wallet is a SQL Server database which can be accessed directly with any reporting solution such as Excel or PowerBI.  

MAISED is available to our clients in three packages:
* MAIS shared, for clients with a shared account, where clients share a database while each client can view and edit only own data
* MAIS premium, for clients with a premium account, where each client has own database schema, with faster access and direct access to data on Azure SQL database via a private database login. Your dashboards, Excels can consume all data directly.
* MAIS VIP, for clients with additional requirements, MAISED run in a standalone box with additional modules for decision making, data editing. 

MAISED maintains business information configuration for multiple company sites, business domains, and subsidiaries, including those with different information structures, regions structure, events calendars.

MAISED functionality
* Real-time import of external and intercompany transactions from database sources or APIs.
* Configurable information structure of business activities, accounts, segments, regions for subledgers, hierarchies, and more.
* Rule-based transaction classification and coding by business activities/accounts (work, capacity, assets, client scores NPS, revenue, expenses, etc.).
* Calculating and tracking aggregations, balances (by period, account, additional dimension, etc.).
* Automated generation of charts, dashboards, reports  (intraday, daily, weekly, monthly, yearly).
* Customizable report templates with drag and drop group by structures, both static and dynamic.

Value: more accurate recording and reporting of business transactions across multiple business entities, faster data consolidation and monthly/yearly close.

