1. ### TITLE

### ABSTRACT

### INTRODUCTION
- INTRODUCTION TO PROTEOMICS:

  Proteomics is the study of structure and function of complete set of proteins present in a cell,organ or organism at 
  given time.It can be used for study of protein-protein interaction,identification of posttranslational modification and 
  analysis of two or more proteins.We are in the golden era of proteomics,where mass spectrometry (MS) based proteomics
  are publicly available in many repositories.In 2011, ProteomeXchange(PX) consortium has adopted a unified framework to 
  enable rapid dissemination of proteomics datasets existing in different repositories (PRIDE, MassIVE, PeptideAtlas, 
  jPOST and iProX). PX follows the Minimum Information About a Proteomics Experiment (MIAPE) guidelines for the metadata; 
  it provides only minimal information such as the title, description, species, modification, instrument, keywords and 
  links to the repository etc.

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



### APPENDIX
**00-get-hrefs-jpost.py**

```{python}

# -*- coding: utf-8 -*-
"""
Spyder Editor

This is a temporary script file.
"""
#---This program involves the recursive working of clickable button and extraction of href_id from table_contents---#

import time                                                                    #import time module
from selenium import webdriver                                                 #import webdriver module from selenium
import lxml.html as html                                                       #import lxml.html module
# from selenium.webdriver.common.Keys import Keys
#-----------
#Aagam Mishra
#-----------
def extract_tb(page_source):                #function to extract table
    page_content=html.document_fromstring(page_source)      
    table = page_content.getchildren()[1].getchildren()[13].getchildren()[2].getchildren()[4].getchildren()[8].getchildren()[1].getchildren()     #using getchildren() function to inspect and extract element
    href = []                          #assigning empty list
    for number in range(0,40):         #Running for loop from 0 to 40
        if number % 2 == 0:            #using condition to get href id present in even position
            href.append(table[number].getchildren()[0].getchildren()[0].get('href'))  #Appending table href_id to empty
list                                                                         
    return href


driver = webdriver.Firefox()
time.sleep(5)
jpost_href = []
for i in range(1,15):  #Applying for loop for clickable buttons from 1 to 14
   if i==1:            #Condition for automatically running the first page and extracting table contents
      driver.get('https://repository.jpostdb.org/') 
      time.sleep(4)    #defining loading time for page i.e. 4 seconds
      page_source=driver.page_source
      jpost_href.append(extract_tb(page_source))
   else:
      driver.find_element_by_xpath("//a[@data-page=%d]" % (i)).click() #using xpath to find location of particular button
      page_source=driver.page_source      
      jpost_href.append(extract_tb(page_source))

hrefs=[]
for i in jpost_href:  #for loop for appending all href_id in a single list
    for j in i:
        hrefs.append(j)
        
import pickle   #importing pickle module for object that is already serialized
output = open('hrefs-jPOST.pickle','wb') # opening a file and writing it to binary
pickle.dump(hrefs,output)                #dumps an object to a file object
output.close()
```

**01-hrefs-to-project-details.py**

```{python}
# -*- coding: utf-8 -*-
"""
Created on Mon Jun 24 20:21:03 2019
@author: Aaga
"""
#---This program involves the recursive working of href_id and extraction of xml file from each id----# 

import time
from selenium import webdriver

import pickle
import lxml.html as html

hrefs = open('hrefs-jPOST.pickle', 'rb') #opening file and reading it to binary
hrefs_data = pickle.load(hrefs)          #loading an object to a file object
hrefs.close()

driver = webdriver.Firefox()
page_contents = []
for href in hrefs_data:              #running for loop to open each href_id
    webpage = 'https://repository.jpostdb.org/' + href 
    driver.get(webpage)
    time.sleep(4)
    page_source=driver.page_source
    page_content=html.document_fromstring(page_source)
    page_contents.append(page_content)
     #xmls.append(t.getchildren()[0].get('href'))
   
    
def extract_href(x):      #defining a function for extracting each xml file
    tb = x.getchildren()[1].getchildren()[13].getchildren()[2].getchildren()[0].getchildren()[3].getchildren()[0].getchildren()
    # to find XML file
    idx = []
    i = 0
    for element in tb:      
        out = element.getchildren()[0].text
        if out == 'XML file':         #if element gets xml file then append it to index
            idx.append(i)
        i = i + 1
    # href elemnt
    output = tb[idx[0]].getchildren()[1].getchildren()[0].get('href')
    return output


i = 0
xmls = []
for page in page_contents:
    print(i)
    xmls.append(extract_href(page))
    i = i + 1
    


import pickle
output2=open('hrefs-to-project-details.pickle','wb')
pickle.dump(xmls,output2)
output2.close()  
```

**02-Project-Details.py**
```{python}
# -*- coding: utf-8 -*-
"""
Created on Mon Jun 24 22:08:03 2019
@author: Aaga
"""
#---This program involves recursive working of xml file as well as extraction of data ---# 

import urllib 
import pickle

project = open('hrefs-to-project-details.pickle', 'rb')
hrefs = pickle.load(project)
project.close()

import os               #importing os for getting current xml directory
#os.mkdir('./xml')
i = 1
for p in project_data:        #defining for loop for opening each xml file,reading and writing data from their
    file=urllib.request.urlopen('https://repository.jpostdb.org' + p)
    data=file.read()
    file.close()
    output =  '.' + p
    print(i,'=',output)
    i = i + 1
    filehandle = open(output,'wb')
    filehandle.write(data)
    filehandle.close()
```
