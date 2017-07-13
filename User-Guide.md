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
On the Figure 3 is presented the project view, which is the first view of the wizard. The purpose of this screen is for user to choose either he/she wants to define a new project or load and continue developing rules for some previously defined project.
***
![Figure 3: Project view in wizard](https://github.com/nikolamilosevic86/TabInOut/blob/master/Screenshots/Screen1.png)

**Figure 3:** Project view in wizard
***
On the Figure 4 is presented the main rule screen. On this screen user can add, edit, delete or rearrange the rules for information extraction. Rules are applied in the order they are ordered in this view. Therefore, rearranging may be in certain situations necessary. Also in this screen user can clear up the table there the extracted information is stored (Clear DB Table button) or configure database which will be used (Configure Database button), which will open the screen presented on Figure 5. On database configuration screen user should define host name, port number, username, password of the database and the name of the database.

***
![Figure 4: Main rule screen](https://github.com/nikolamilosevic86/TabInOut/blob/master/Screenshots/Screen2.png)

**Figure 4:** Main rule screen
***
***
![Figure 5: Database settings screen](https://github.com/nikolamilosevic86/TabInOut/blob/master/Screenshots/Screen7.png)

**Figure 5:** Database settings screen
***

When adding new rule, user will be presented with view presented on Figure 6. In this screen user need to define the name of the rule and the type of the data he/she will be looking for. The rule cannot be later renamed neither value type can be changed. All other characteristics of the rule can be edited. However, these two characteristics define the fundamentals of the rule and cannot be edited. If user made a mistake, he/she will need to remove and add rule again. Rules can be looking for numeric, categorical or string values. Depending on the user choice, the diagram flow will differ based on the recipe presented on Figure 2. For some data types certain information are required,
while for the others are not. The example can be unit which is required for numerical values, but not for string and categorical values.

# Processing methodology

The processing methodology depends on whether or not semantic resource was used in order to create a cue list.
In case semantic resource was not used and lexical cues were provided by the user, our algorithm iterates over the defined rules. For each table in the database it checks metadata, such as pragmatic class of the table. If the pragmatic class is different than expected, it disregards whole table, not analysing any of its cells. Lexical cues have defined white list and blacklist with possible locations of these cues. Firstly white list is checked. Since database table generated by table annotator already contains table headers, stubs and super-rows in columns, the algorithm only needs to check these columns for analysed table cell. In case multiple headers, or stubs, they are concatenated in the database. If the lexical cue is found on the target location, the algorithm checks location and cues from the black list. In case cue from the black list exist, the cell is disregarded and no further processing is done on that cell. In case cue from black list does not exist, algorithm moves to syntactic analysis. Algorithm iterates over the defined syntactic rules. The rules should be ordered so the most complex ones should be on top and processed first. Once the algorithm finds the best matching rule, it uses it, processes data according to it and disregards the following ones. The rule is splitting the data into the groups using regular expression and to each group is associated meaning. The association with the meaning is called semantic explanation for certain group (the one enumerated). In case the some rule’s semantic explanation contains cues in square brackets ([ or ]), the cues are looked for in header and stubs. If the cue is found, algorithm will apply that semantic explanation to the extracted group. Otherwise, it will use explanation without cues. The groups that were matched with syntactic rules and its explanations are extracted. In case extracted information are numerical, cell, headers and stub is searched for mentions of possible units. In case some of the possible units are matched that unit is extracted. Otherwise, default unit is stored in the database.

In case semantic resource is used for defining cues, the processing is executed differently, since semantic annotations are stored in stand-off manner in the database. The stand-off annotations are only related to the cell’s content, so headers, stubs and supper-rows annotation cannot be accessed directly. The processing starts with selecting cells that are in appropriate location (selected by user) that contains defined annotation. In case the header cell is annotated, the column that is defined by that header is selected and the data cells are analysed. In case stub is annotated, row that is defined by that stub is selected. When the super-row is annotated, rows between the selected and the next super-row are selected and analysed. Each selected data cell is checked against black cue list. Cues are looked at places that were defined by the rule author. In case cue from the black list is not on the selected places, the algorithm processes content of data cells by using syntactic rules. Syntactic processing is the same as previous case, when the semantic resource was not used.

# Output format
The output of the Wizard is database table in the same database that was used for input. The table contains PMC number of document and Table order, so the table can be unambiguously identified. Further, table contains name of the information class. Value option is retrieved from the explanations in syntactic rules. Source is information that further defines the value. In case information class was defined in stub or super-row, header is stored in source attribute; otherwise stub value is stored in this attribute. Value attribute contains extracted value. Unit is used only with numerical information for storing unit. Cue rule and syntactic rule are field manly used for debugging storing the name of the rules that extracted given information.
***
![Database table of the output](https://github.com/nikolamilosevic86/TabInOut/blob/master/Screenshots/OutputTable.png)

Database table of the output
***

# Older version
Older version of user guide can be found of the following link:
[User Guide](https://github.com/nikolamilosevic86/WIET---Wizard-for-Information-Extraction-from-Tables/blob/master/WIETGuide.pdf)