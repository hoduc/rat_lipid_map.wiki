# *** Documentation ***
## --- Setup:
###* DB : PostgreSQL 9.5.5 

> DOWNLOAD : https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

-- MAKE SURE YOU SELECT VERSION [**9.5.5**]. Never select latest version, as though how latest it is, it likely has bug and feature we probably do not need. ALSO SELECT THE OPTION FOR JDBC AFTER IT HAS FINISHED INSTALLING THE DB.

-- Open **pgAdmin**, log in with the passwords you provided during the installation. 

-- Make it a name of tester

**Role Privilege**

-- Rightclick Login Role > Create new user tester1 

-- Make him belong to group tester above, so we inherits all the rights/permissions that group tester has.

-- Were going to create a new database.

-- Lets call it test database with tester as the owner

-- Give the following privileges to group tester

-- Add tester group privilege as default privilege. Select role, click add/change

##-- Rational: Why do we need DB or database. 
Think of it like warehouse storage where all the goods are. Delivery man takes requests and find the requested items for the closest datawarehouse he knows of. Were going to store our info( lipids and all that jazz) in postgre DB. However, DB only understands data in the form of table. Table is … nxn matrix where each row is a record.  For e.g, we would have a lipid_class table ( and the same is true for the organ table –“sub-fat, spleen,etc”)

Id | name
---|------ 
1  | CL
2  | Cer
3  | LPC

….

And organ table

Id |name
---|--------
1  | spleen
2  | subfat


It looks like excel in the very least. The table above can answer the following questions: “ What is lipid class you have in stored right now? I need to get fat real quick.” But how do I get : “Give me all the lipid molec  of class CL and organ spleen.” For this we actually need the 3rd table that stores information( that is from the excel files that you guys calculate). This table would have reference the Ids from the lipid_class and organ table. For e.g: say the only 2 records I have are:

Lipimolec| lipid_class_id |organ_id 
--------------|--------------------|---------------
CL1           | 1                  | 1 
Cer           | 2                  | 2

As we can see, to answer the aforementioned question, we see that we only have one record : CL1, 1(->CL), 1(->organ). What we just did is called joined in DB world where to retrieve more info about a field we join them with simple table. Get it !!!!

In SQL, it would look like so. Report is the 3rd table just mentioned.

We still need to solve the **first world problem** ,  that is  how do we insert data into this database. The data is stored in excel format and we  do not want to copy row by row and insert into database; this is not what a sane person would do. There gotta be a better way. Enter python sql generation. 


**[ READ BEFORE YOU DO. DONOT DO AS YOU GO]**

--First, we are going to convert the data to csv. Open up your excel data. For each sheet do the following:
 File > Save as csv. You may need to “Set active sheet"

Name them by organ and percent: For e.g : spleen_lipids_percent.csv, spleen_lipid.csv ; for reason that will be discussed shortly.

Look at the **script/data** folder. We have **[report]**, **[percent]**, **[relation]** as intended. The **sql_gen.py** script looks at these 3 folders for csv to insert data into our database. Let’s go into detail what **sql_gen.py** does with csvs in those folders.

**[report]**: (lipid_molecule, organ, lipid_class) relationships

- naming convention: [organ]_lipids.csv . Note: the [] is just separator, do not include  them as filename.e.g: for all the lipids in spleen : spleen_lipids.csv. N-gram words should be separated by “_”(underscore). e.g : For subcutaneous fat : subcutaneous_fat_lipids.csv

- the python script: looks to see if the lipids class exist in ‘lipid_class’ table and insert if otherwise. Then it insert lipidmolec into ‘lipid_molecule’ table as well as ‘lipid_molecule_percent’ table (PARTIALLY, details are discussed at [relation] section)

**[percent]** : (lipidclass, percent,organ) relationships => percents of each lipidClass for the given organ

- naming convention:  [organ]_lipids_percent.csv. Same as [report].
- python: same as [report] but it will only insert data into ‘lipid_class_percentage’ table


**[relation]** : (lipid_class/lipid_molec, percent, organ) relationships => percent of each lipidClass/lipidmolec in the sampled(?) organ

- nameing convention: [lipid_class](lipidmolec_?)_lipids_percent.csv.  The (?) is optional. It is there to differentiate lipidmolec from lipid_class. e.g: CL_lipids_percent.csv is percents of CL for all the organs stated in the csv while CL_lipidmolec_lipids_percent.csv is percents each Lipidmolecule for all the organs stated in the csv.

- python: it will insert data into ‘lipid_class_percent’ table and update the percent column of ‘lipid_molecule_percent’ that is by default 0 at [report] step and thus the data is complete(hopefully)

However, we **DO NOT** run the script yet because no table has been created yet.


###-- Server code

++ Open commandline and go to the folder you just extracted the zip file. Give permission to file name sbt and the same file name in sbt-dist/bin : 

>**chmod +x sbt sbt-dist/bin/sbt**

++ Run sbt . It would take a while 

>**./sbt run**

++ First time it should take a while to download all the package it needs. When you see Running Netty at localhost:9000 we are good to go. 

++ Go to your web browser and type in : 
> localhost:9000. 

First time it should return  a red page that asks you “Apply script”. Go ahead and do that….The home page should load

++ Now is the time to insert our data into the database.

###Database insertion

Python dependencies: **psycopg2** (The library that let python connect to postgresql programmatically)

###Install instruction(Mac OS):

  ++ export PostgreSQL bin path : 
> **export PATH=$PATH:/Library/PostgreSQL/9.5/bin** 

  ++ install psycopg2: 
> **sudo pip install psycopg2**

  ++ Fixing old library(If running sql_gen.py gives error)

Note: the python lib is whatever the path output by the error when first run sql_gen.py

> **sudo install_name_tool -change libpq.5.dylib /Library/PostgreSQL/9.5/lib/libpq.5.dylib /Library/Python/2.7/site-packages/psycopg2/_psycopg.so**

> **sudo install_name_tool -change libcrypto.1.0.0.dylib /Library/PostgreSQL/9.5/lib/ libcrypto.1.0.0.dylib /Library/Python/2.7/site-packages/psycopg2/_psycopg.so**

> **sudo install_name_tool -change libssl.1.0.0.dylib /Library/PostgreSQL/9.5/lib/ libssl.1.0.0.dylib /Library/Python/2.7/site-packages/psycopg2/_psycopg.so**

And run the python script. Hopefully, there is no error. Then mess with the website

### Install instruction[Window]

>Download psycopg2 with corresponding python version from here : http://www.stickpeople.com/projects/python/win-psycopg/

### sql_gen.py script

After installing **psycopg2** and placing data(csvs) into data folders under **script/**, we are ready to run sql_gen.py

> python sql_gen.py truncate-first debug

truncate-first(optional) : will delete all the data from the database before inserting 

debug(optional) : print out the operation that the script is doing

