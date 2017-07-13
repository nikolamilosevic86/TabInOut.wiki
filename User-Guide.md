# Introduction

Wizard for information extraction from tables (WIET) is a GUI tool for generating information extraction rules (including structural, linguistic, syntactic and semantic) from tables in biomedical literature. The tool facilitates rule creation with the Graphical User Interface (GUI), performs information extraction and stores the data into the selected database. The motivation behind the project is to create an easy to use environment for people that do not necessarily need to be professionals in software engineering for developing table information extraction rules. The tool primarily should enable information extraction from tables in biomedical domain and is aimed to help professionals from biology, pharmacology and medicine domain to extract information easier from tables.

The methodology for information extraction and the flow of the wizard depends on the type of information that should be extracted. We identified three main data types: numeric, categorical and string. Numeric data is presented as one or more numeral divided with optional formatting symbols, such as plus-minus sign, brackets, dashes, etc. They can semantically present either single measured value or cumulative statistical data for certain population, such as mean values, standard deviations, ranges, percentages, etc. Categorical values are textual; however they are defined and limited to certain set of strings. String values are unlimited and can, but don’t need to comply with certain syntactical rules.

Tables are more complex structures than text. Text is also necessary to analyse from the multiple perspectives and define rules for all of them (lexical, syntactic, semantic). We analyse tables from functional, structural, syntactic, lexical, pragmatic and semantic perspective. Information extraction rules are not defined only over one space, but in many cases they span over several of these perspectives. For example, if we are looking for certain word in the header of the table, we need to define the cues and syntax of the word/phrase we are looking for (lexical, syntactical) and location of the cell (functional and structural). Table extraction rules require the overlaps, but it is possible to structure the rule creation. In the beginning rule metadata are defined, such as Information class, pragmatic class of the table, possible and default unit for numerical values and possible categories for categorical. In the second step, user defines lexical cues and functional location where the cue should be searched for. At the end syntactic rules are defined.
Processing iterates through rules and applies them on the table data, extracting information and storing the extracted data to the database. Again, extraction methodology depends on the extraction value type and how the rules were defined. For numerical values, syntactic rules are applied. In the case of categorical data, possible categories are consulted. In the case of the string value, the content of the cell is either extracted as a whole or in case syntactic rules are defined, the part that matches at least one of them is extracted.

# Requirements and pre-requisites

Wizard for information extraction from tables is written in Python 2.7. It uses Tkinter and Tix package. It also retrieves table data and stores extracted data to MySQL database. The database need to be filled with the data from TableAnnotator program, that transforms tables from papers in XML format to the relational data and annotates functions of the cells and structural relationships between the cells. In the case data is from biomedical domain, it is advisable to annotate the content of the cells with UMLS using MetaMap. These annotations can be later used by the Wizard for Information Extraction from Tables. System should contain the following for extracting information:
Python 2.7
* MySql package for Python (recommended installation through pip)
* MySql server or XAMPP/LAMPP
* Java Runtime engine and Java Development Kit
* TableAnnotator
* MetaMap
* WIET

The program pipeline should include the following:

1. Collecting documents in one folder
2. Create database using TableAnnotator/DataBaseFileDrugs.sql
3. Running TableAnnotator over the files
4. Running Pragmatic classifier using TableAnnotator/src/classifiers/SpecPragmatic.java
5. Running UMLS annotation using TableAnnotator/src/Annotation/MetaMapAnnotationMain.java
6. Developing extraction rules using WIET
7. Running WIET

The pipeline facilitates information extraction process from PMC or DailyMed XML documents to the final stage when the information is extracted and stored in the database in the structured format that can be easily queried.

# TabInOut wizard workflow

The flow of the wizard views is presented in the Figure 1. The wizard allows multiple projects to be defined. Each project should define one information extraction processing task. User is able to define multiple rules per project. Every rule consists of (1) metadata, (2) lexical cues with functional targets and (3) syntactic rules. As the rules are made, they are store on the file system as a set of files that describe user selections and crafted rules. The rules follow the recipe of necessary information for information extraction. The recipe can be seen on Figure 2. In the wizard controlled and uncontrolled string type of data were merged into the single data extraction data type.

***

![Storyboard of TabInOut](https://github.com/nikolamilosevic86/TabInOut/blob/master/Screenshots/WorkFlowTabInOut.png)
**Figure 1:** Wizard storyboard

***


We will explain in more details mechanism of creating and storing the rules by walk through the views of the wizard.

***
![Figure 2: Information that need to be defined for information extraction task for each value type](https://github.com/nikolamilosevic86/TabInOut/blob/master/Screenshots/WizardWorkflowComplete.png)
**Figure 2:** Information that need to be defined for information extraction task for each value type
***


# Older version
Older version of user guide can be found of the following link:
[User Guide](https://github.com/nikolamilosevic86/WIET---Wizard-for-Information-Extraction-from-Tables/blob/master/WIETGuide.pdf)