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