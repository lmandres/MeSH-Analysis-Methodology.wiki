## Welcome to the MeSH Terms Analysis Methodology Wiki!

This page provides specific instructions on running the MeSH Terms Analysis Methodology Script described in _citation_.

Please note that directions for installing and running this script are current as of 12 May 2016.  These directions have been tested on a Windows XP SP2 system.

### Installation of Prerequisite Programs.

The following programs need to be installed on a machine running Windows:

- Python 3.4 or later.
- SQLiteStudio

Download Python from https://www.python.org/downloads/ and install by running the executable.  These directions assume that the Python executable was installed in _C:\Python34_.

Download SQLiteStudio from http://sqlitestudio.pl/.  Extract the Zip file into the desired directory.  These directions assume that the SQLite browser executable was installed in _C:\SQLiteStudio_.

### Download the PubMed Search Script

Download the Zip file of the PubMed Search Script at https://github.com/lmandres/PubMed-Publications-Search/archive/master.zip.  Extract the Zip file into the desired directory.  These directions assume that the PubMed Search Script was extracted to _C:\PubMed-Publications-Search-master_.

### Insert Investigators into the PubMed Search Database

Open a DOS command prompt and type the following command:

    C:\SQLiteStudio\SQLiteStudio.exe C:\PubMed-Publications-Search-master\pubmed_db.sqlite

In the opened database, right click on **tbl_Search_Persons**.  Select **Edit the table** in the menu.  In the opened window, click the **Data** tab to add the investigators into the table.  For each new row, a unique number needs to be entered for the columns **Search_Person_ID** and **PERSON_ID**.

![SQLiteStudio Screen Shot](https://raw.githubusercontent.com/lmandres/MeSH-Analysis-Methodology/master/sqlitestudio_screenshot_1.PNG)

### Replace the pubmed_conf.xml in the PubMed Search Script directory

Delete pubmed_conf.xml in _C:\PubMed-Publications-Search-master_.  You can do this in the DOS command prompt by typing:

    del C:\PubMed-Publications-Search-master\pubmed_conf.xml

Download the file at https://raw.githubusercontent.com/lmandres/MeSH-Analysis-Methodology/master/pubmed_conf.xml.  Save the file by right-clicking on the link, selecting **Save Link As**, and saving the file into _C:\PubMed-Publications-Search-master_.

### Execute the PubMed Search Script

Type the following into the DOS command prompt:

    cd C:\PubMed-Publications-Search-master

Execute the PubMed Search Script by entering the following command into the DOS command prompt:

    C:\Python34\python.exe search_pubmed.py
    
