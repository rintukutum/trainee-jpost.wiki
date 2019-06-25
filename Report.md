1. ### TITLE

### ABSTRACT

### INTRODUCTION
- INTRODUCTION TO PROTEOMICS:

  Proteomics is the study of structure and function of complete set of proteins present in a cell,organ or organism at 
  given time.It can be used for study of protein-protein interaction,identification of posttranslational modification and 
  analysis of two or more proteins.

- INTRODUCTION TO PROTEOMICS METADATA:

  Proteomics Metadata are information about experimental context and analysis tools used for determination of 
  proteins.Datasets from more than 900 different taxonomic identifiers are available in the PX repositories.Since 
  proteomics dataset is partially understood,there is great opportunity for orthogonal reuse of public data.

- INTRODUCTION TO ProMetaDB:

  Proteomics Metadata DataBase contains curated meta information(phenotypes, conditions/concentrations and their 
  associated raw/processed files) for all existing proteomics studies.Retrieval of metadata has been done from 
  existing resources like PeptideAtlas,jPOST,PRIDE,MassIVE.ProMetaDB enables researchers to perform easy and rapid 
  acquisition of existing datasets for discovering novel peptides/proteins.

- INTRODUCTION TO jPOST:

  Proteomics database jPOST(Japan ProteOme STandard Repository/Database) was developed in 2015 to integrate proteome 
  datasets generated from multiple projects and institutions.jPOSTrepo has unique features such as high-speed file upload 
  system and user-friendly interface with open-source libraries;all of the submission operations can be completed within a
  web browser.

- INTRODUCTION TO Web Scraping:

  Web Scraping is the technique for extracting web elements ranging from simple extraction robots to online meta-servers.
  The focus is to set a data scraping pipeline, with minimal programming effort and answer number of practical needs.
  
### OBJECTIVES
- Develop a web scrapping application to retrieval proteomics metadata from jPOST
- Create a database of publicly available proteomics studies in jPOST

### MATERIAL METHODS
- Python 3.7

  Python 3.7.3 is the third maintenance release of python 3.7 with several features such as Dataclasses,
  Improved deprecationWarning handling,Built-in() breakpoint,context variables and python documentation translation.
  
- Selenium
  
  Selenium Python bindings provide a simple API to write functional/acceptance tests using selenium WebDriver.Through 
  Selenium Python API we can access all functionalities of Selenium WebDriver such as Firefox,Chrome etc in an intuitive 
  way.
   
- lxml
  
  lxml is a Pythonic ,mature binding for libxml2 and libxslt libraries. It provides safe and conveinent access to these 
  libraries using ElementTree API.It extends ElementTree API  significantly to offer support for XPath,XML schema,XSLT
  and much more.


- Approach/Flowchart

  1. Install Anaconda.

  2. Select the path and go to advanced setting of pc and open environmental variables.select the path and click on edit 
     button to set environmental variable.For eg.

     "C:\Users\Aagam\Anaconda3;C:\Users\Aagam\Anaconda3\Scripts;C:\Users\Aagam\Anaconda3\Library\bin"

  3. Open Anaconda prompt and type the command "python3 -m pip install --upgrade pip" to install pip of latest version.
     After that type the command "pip install selenium or conda install selenium" for accessing selenium webdriver.

  4. For installation of Geckodriver,first download the latest version for windows 64 bit and then unzip the file by 
     clicking on extract here.After that copy the file in some new folder let's say Geckodriver. Copy the path 
     and paste it in environmental variable.After that restart the computer ,the error for geckodriver for executable path 
     will be removed. 
  
  5. Now we can type our program in spyder.

  6. We will first create a link to open url through selenium webdriver.After that we will inspect the clickable buttons 
     from 1 to 14 using for loop and xpath.
  
  7. For Extracting table from each page,import lxml.html and define the function let's say "extract_tb" .Again inspect 
     the table element and extract particular element from page_content using getchildren() function.
  
  8. Apply for loop and a condition to extract "href ID" present in the even position and append it to a empty list.Now 
     import pickle ,which basically have two functions.First to dump object to a file object and second one is load,
     which loads an object to a file object.
  
  9. Create a new file and extract information present inside the xml file.For that, we will run a for loop and apply 
     condition if element gets Xml file,extract that href element.Again import pickle to dump file object.

  10. Create a new file and import urllib and os module.Run the for loop for reading and writing data from file.       
    
### RESULTS AND DISCUSSION

### CONCLUSION


### REFERENCE
- [PMID-20948568] - Kondethimmanahalli Chandramoulli and Pei-Yuan(2009) Quian Proteomics:Challenges,Techniques and 
                    Possibilities to Overcome Biological Sample Complexity.

- [PMID-23632294] - Glez-Pena D,Lourenco A,Lopez-Fernandez H,Reboiro-Jato M,Fdez-Riverola F(2014) Web Scraping 
                    Technologies in an API World.

- [PMID-6324006] - Yuki Moriya,Shin Kawano,Shjiro Okuda (2018) The Jpost environment:an integrated proteomics data
                   repository and database.

- [PMID-28118949] -Lennart Martens and Juan Antonio Vizcaino (2017) A Golden Age For Working With Public Proteomics Data.