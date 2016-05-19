This page provides specific instructions on running the MeSH Terms Analysis Methodology Script using MS Access on WinXP described in _citation_.

Please note that directions for installing and running this script are current as of 18 May 2016.  These directions have been tested on a Windows XP SP2 system.

### Installation of Prerequisite Programs.

The following programs need to be installed on a machine running Windows:

- Python 3.4 or later.
- Microsoft Access 2000 or later
- PyODBC

Download Python from https://www.python.org/downloads/ and install by running the executable.  These directions assume that the Python executable was installed in _C:\Python34_.

Microsoft Access needs to be installed on the computer for this script to work using the Microsoft Access database.

Install PyODBC by opening a DOS command prompt and typing the following command:

    C:\Python34\python.exe -m pip install pyodbc

### Download the PubMed Search Script

Download the Zip file of the PubMed Search Script at https://github.com/lmandres/PubMed-Publications-Search/archive/master.zip.  Extract the Zip file into the desired directory.  These directions assume that the PubMed Search Script was extracted to _C:\PubMed-Publications-Search-master_.

### Download the Microsoft Access version of the PubMed Database

Download the file at https://github.com/lmandres/MeSH-Analysis-Methodology/raw/master/pubmed_db.mdb.  Save the file by right-clicking on the link, selecting **Save Link As**, and saving the file into _C:\PubMed-Publications-Search-master_.

### Insert Investigators into the PubMed Search Database

Open a DOS command prompt and type the following command:

    C:\PubMed-Publications-Search-master\pubmed_db.mdb

In the opened database, double click on **tbl_Search_Persons**.  In the opened window, add the investigators into the table.  For each new row, a unique number needs to be entered for the columns **Search_Person_ID** and **PERSON_ID**.

![MS Access Screen Shot](https://raw.githubusercontent.com/lmandres/MeSH-Analysis-Methodology/master/msaccess_screenshot_1.PNG)

Close the PubMed Search database.

### Replace the pubmed_conf.xml in the PubMed Search Script directory

Delete pubmed_conf.xml in _C:\PubMed-Publications-Search-master_.  You can do this in the DOS command prompt by typing:

    del C:\PubMed-Publications-Search-master\pubmed_conf.xml

Download the file at https://raw.githubusercontent.com/lmandres/MeSH-Analysis-Methodology/master/pubmed_conf.xml.  Save the file by right-clicking on the link, selecting **Save Link As**, and saving the file into _C:\PubMed-Publications-Search-master_.

### Modify the pubmed_conf.xml settings file

Open the pubmed_conf.xml file in a file editor by typing the following in the DOS command prompt:

    write C:\PubMed-Publications-Search-master\pubmed_conf.xml

Modify the email address at **&lt;BiblioAnalysisSettings&gt;&lt;SearchPubMedSettings&gt;&lt;EMailAddress&gt;** to an email address for a contact at the institution in case the script does not query PubMed properly.

Modify the settings at **&lt;BiblioAnalysisSettings&gt;&lt;DatabaseConnection&gt;** to reflect the following:

    <DatabaseConnection type="PyODBCDriver">
        <Driver>Microsoft Access Driver (*.mdb, *.accdb)</Driver>
        <DBQ>pubmed_db.mdb</DBQ>
    </DatabaseConnection>

### Execute the PubMed Search Script

Type the following into the DOS command prompt:

    cd C:\PubMed-Publications-Search-master

Execute the PubMed Search Script by entering the following command into the DOS command prompt:

    C:\Python34\python.exe C:\PubMed-Publications-Search-master\search_pubmed.py

### Download MeSH Analysis Scripts and Supporting files

Download the file at https://raw.githubusercontent.com/lmandres/MeSH-Analysis-Methodology/master/update_mesh_descriptors.py.  Save the file by right-clicking on the link, selecting **Save Link As**, and saving the file into _C:\PubMed-Publications-Search-master_.

Download the file at https://raw.githubusercontent.com/lmandres/MeSH-Analysis-Methodology/master/generate_pajek_-_mesh_terms.py.  Save the file by right-clicking on the link, selecting **Save Link As**, and saving the file into _C:\PubMed-Publications-Search-master_.

Download the file at https://raw.githubusercontent.com/lmandres/MeSH-Analysis-Methodology/master/meshDescriptorTreeCategories.txt.  Save the file by right-clicking on the link, selecting **Save Link As**, and saving the file into _C:\PubMed-Publications-Search-master_.

Download the current MeSH Terms file from NIH from https://www.nlm.nih.gov/mesh/download_mesh.html.  Save the files into _C:\PubMed-Publications-Search-master_.  The necessary files are the Descriptors MeSH XML file and the Qualifiers XML file.  The names for these files will vary but are generally in the format of **descXXXX.xml** and **qualXXXX.xml** where XXXX is the current year.

### Modifying the pubmed_conf.xml settings file

Open the pubmed_conf.xml file in a file editor by typing the following in the DOS command prompt:

    write C:\PubMed-Publications-Search-master\pubmed_conf.xml

Modify the file name at **&lt;BiblioAnalysisSettings&gt;&lt;ClassifyMeSHTermsSettings&gt;&lt;MeSHDescriptorsFileName&gt;** to match the Descriptors MeSH XML file name downloaded in the previous step.  Also, modify the file name at **&lt;BiblioAnalysisSettings&gt;&lt;ClassifyMeSHTermsSettings&gt;&lt;MeSHQualifiersFileName&gt;** to match the Qualifiers MeSH XML file name downloaded in the previous step.

### Executing the update_mesh_descriptors.py script

In the DOS command prompt, type the following:

    C:\Python34\python.exe C:\PubMed-Publications-Search-master\update_mesh_descriptors.py

### Executing the generate_pajek_-_mesh_terms.py script

In the DOS command prompt, type the following:

    C:\Python34\python.exe C:\PubMed-Publications-Search-master\generate_pajek_-_mesh_terms.py