## Why we optimize the Sequencing pipeline:
* Hiam need to start by collecting data through google forms/csv files -> slow down the workflow\
* Illumina has limited storage space and cannot store all the runs\
* The info about the samples, runs, libraries are separated and it is hard to get the details of historical runs to rerun the sequencing\
* The indexed used by Illumina and Ceto pipeline are reversed. Generating Sample files cost time and confuse people\
* Building a integrated DBMS for bioinformatics is the trend and right choice for the future research
* .etc\
## Current functions
* Front end - User and group management (add user - control admin or not, limit access to the database)\
* Front end - login and logout \
* Back-end - tables created - Sample, Run, Library, LibraryPrep, LibraryIndex, Pool, Users and 6 other auth-admin tables\
* Add entities through the pop-up window (e.g. add sample/library Index .etc through the Library table)\
* Back end - Query to get the results of run and sample or library info \
* Served on the iMac on 2nd floor on Python Virtual Environment for Django\
* Codes on GitHub (currently open source) - Local version is few commits ahead of Git master\
## To do
* Fix connection with Git\
* Add upload options on the web page to submit samples\
* Add export reports functions\
* Fix the bugs of updating library table\
* Work closely with Hiam to confirm the desired functions \
## Better to have 
Generate sample file as csv from database\
With well protection of privacy, build the system that can be used by users (like Clarity LIMS)

