Meeting minute documentation page

# **_JUNE 1ST_**

## Group Meeting 4:15PM-5:15PM

- Practice and last edits on Presentation at 6:00PM

---------------------------------------------------------

# **_JUNE 2ND_**

## 6.2.2021 Grant Jones Documentation

- Created codesandboxio project with Dylan and finalized React framework for development

- Installed GPT-2 tech stack

- Researched GPT-2


## Haydar Meeting 6.2.2021 8:00am-9:00am

Before Client Meeting:

- Everyone research and get a good fundamental understanding of GPT-2, data lakes, and NLTK/NLP

- We should all do the sample code for NLP and GPT-2 soon

- Create document of questions we have for him

## Team Meeting 6.2.2021 9:00am-9:30am


-Discussed installing tensorFlow for GPT-2
https://github.com/openai/gpt-2/blob/master/DEVELOPERS.md

```
pip install https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-1.12.0-py3-none-any.whl
```

-Discussed client questions for meeting at 3

## Client Meeting 6.2.2021 3:00pm-3:30

- Victor: Define Proposal, list expectations, etc

- NDA: N/A

- VCS: Github

- Downsize database searching

- Base GPT(NLP Preloaded), use to train

- May use GPT-3 but may have to write to 
Microsoft

- GPT-3 may be able to do more for SQL

- SQL will query and send reports based on what it gets from 
GPT-2

- Can use a service layer

- Going to be given 10+ input(Database Related[Expected Output: Filename/Directory])

- Construct Lexical statements: Stretch goal

- Can use own database(needs specific structure)

- Meta data scanner

---------------------------------------------------------

# **_JUNE 8TH_**

## Client Meeting 6.8.2021 4:30pm-5:00pm

- Flask/Django Needed

- Train Data for Tables and Columns

- Train on sentence structure(How many users etc)

- Ask Client Thursday about 3 different data sets

- Login and Create new user fully functional

- Web server may not properly interact with database

- Web host may more than likely work with python 
but host it elsewhere

- PHP new Tech

- GPT-2 TECH removed, replaced for GPT-3

- Web Host new tech

---------------------------------------------------------

# **_JUNE 9TH_**

## Haydar Meeting 6.8.2021 8:00am-9:00am

- Make sure to create tasks for all team members

- Be truthful about what's been done or not done with

- Have tasks in github

- Tasks should be assigned for each sprint to specific people(Milestones)

- Make sure to have due dates and progress with it

- "Fix Issue #3"

- Connect code to the task

- Put comments on who did what

- Django already has login/logout

- Develop table hierarchies

- Complete SRS ASAP and include all tasks to spread across
sprints

- Ask Client if current progress is what he wants 

- If so what could be done, if not what could be fixed

- Task List and Configuration ASAP

---------------------------------------------------------

# **_JUNE 10TH_**

## Group Meeting 6.10.2021 10:00am-11:00am

- PHP admin workspace will only be that(Little to no PHP)

- SQL Database will be main 

- May change over to Visual Studio for IDE

- Could be better to use MySQL

## Client Meeting 6.10.2021 3:30pm-4:00pm

- TCP-DS (used for transactions)

- Industry standard, companies run their programs against it
to test accuracy

- Generates Datasets and tables needed(1GB)

- Benchmarking suite as well

- Appendix is most important to project(APPENDIX B)

- Appendix A use for ref too

- Can help to churn out 1:1 queries

- Aim for 20 offshoot queries

- Create questions based off of the business queries

- Django works to have python interact with html

- Generate data sets then create basic questions for yourself

---------------------------------------------------------

# **_JUNE 14TH_**

## Group Meeting 6.14.2021 3:00pm-3:30pm

- SRS Cards almost done

- Have Parts in by 11:00 PM Tonight

- Requirements being set out across this and the last sprint

- Temp changes details of the response given

- Application security for rejecting rogue SQL injections

- Setting to allow switch between SQL Info/Questions

- XAMPP MySQL server

- NFR Application runtime

- NFR Database Response Time

- NFR Accuracy

- User Roles

- Another meeting at 5:00 PM Tuesday June 15th

---------------------------------------------------------

# **_JUNE 16TH_**

## Haydar Meeting 8:20am-9:45am

- GPT can be trained 

- Database to store new db schemas is good 

- Need corpse to train GPT 

	- 1. need big corpse for GPT - schema and questions 

	- 2. after obtaining corpse, split it into training and testing Ex. 80% for training, 20% for testing 

	- 3. give corpus as input to GPT 

	- 4. Raw input for English ?'s after training and testing, will be a connection to db that fetches schema and user question 

	- **Ask user for database schema instead of for database connection 

	- 5. Wire everything up (A-Z) interface tied to functionality login, add new db, etc... 

- study tenfold training / folding + machine learning Consolidate db for AI to one table 

- Focus functional requirements / project focus around central purpose of application ^^^^^^^^^^^^^^^^^^^^^^^^ add these steps to FR 

- FR 7 improve title 

- FR 8 talk about our application, not about OpenAI 

- Merge FR 9 into FR 8 

- FR 10 change title to like "change app" precondition=corpus to be tokenized 

- One person's weekly task is to update the SRS and previous documents -remove entities from FR 

- redo functional requirements completely 

- redo ERD and DB structure

- User login can be for users and admins

- Be more specific with FR4. Connect to Database
	- Its connecting to its own database

- Need corpse to train GPT(Database schemas)

- Afterwards split into training and testing

- Tenfold Training/folding technique

- Give corpse as an input to GPT 

- New input(raw input for English) will be used for testing

- Will fetch schema from database

- Wire everything(interface->functionality, login, db, etc)

- Schema will be imported through text file

- Talk more about the application as opposed to OpenAI

- Precondition: question sent to the application

- Mention the functionality of the program

- Merge Output text box and Response Functional Requirements

- Precondition for FR10 should be the corpse

- Text box misleading for actual component for functionality 

# **_JUNE 17TH_**

## Group Meeting 1:00pm-1:30pm

- Someone needs to figure out how to build gpt corpse
(Link to database and make samples)

- Upload a schema through a text file

- Contain userID, NameofVlalueBeingEvaled, DataType, Boolean Value

- Arbitrary grouping numbers

- Table also needs to be based on Tags to determine or weigh values 
in a sentence

- Researching creating an API vs python

### Tasks

- Fill out what we've done for the week(Everyone)

## Client Meeting 3:30pm-4:00pm

- Complete Business aspect of development

- Industry standard benchmarks to be mentioned in presentations

- Translate schema into a standardized one that it can read

- Then process it to go into the system

- Databases are sometimes based on each other
(need to ask for specifics)

- Use TCP DS in the tools

- Import data and create schema into a database

- One makes databases, other creates translator

- May have to cut some FR/NFR

- Generate Weekly Milestones for Client

# **_JUNE 21ST_**

## Group Meeting 7:30pm-8:00pm

- Schema and examples of how to create sql statement 
for training GPT-3

- New push from grant will be pushed tonight
(Working Web page with templates)

- Need a database(input database) for program

# **_JUNE 24TH_**

## Client Meeting 3:30pm-4:00pm

### Tips

- Have tasks in a special kind of document that list
	- What needs to be done
	- What the status of it is
	- Who is doing the task

### Criticisms

- Needs a tabular format
- Need an overall format to go by
- Make sure everyone is on the same page in terms of progress

### Progress

- Link GPT-3 to program
- Started work on (user)Database side
- Can upload a txt file for database schema
- Prompts user to insert kind of database
- UI partially styled

### Goals

- Be able to spit out generated responses

# **_JUNE 28TH_**

## Group Meeting 10:00am-10:30am

### Tasks

- Work on Design Doc

# **_JUNE 29TH_**

## Class Meeting 6:00pm-8:45pm

### Comments

- Talk about paradigm, protocol, etc.
- Revise API diagrams
- Indicate what's the participation constraint or none
- Change Alternative flow for UC-1(Another way to do it)
- Change 2nd sequence diagram 
- Class diagram need to communicate with an "Object"
- Refactor Class diagram
- Arrows -> implementation for class diagram
- Revise and look at Arrow use in Class Diagram

# **_JUNE 30TH_**

## Haydar Meeting 8:30am-9:30am

- On GitHub add notes for Omari doing all the documentation work. Show what you did w/ the schedule and explain the importance of the role
- Create functional requirements that list everything Grant has done specifically
- FR1-3,4,6
- Add Functional Requirements

- Hardware architecture: what hardware you need and how you are going to integrate it (EC. django hosted w apache/linux or things like that)
- Software architecture: discuss paradigm you're using to develop software 
	- Model view view model -> MVVM/MVVC
	- Needs to contain design pattern/paradigm & maintain code over it
- Communication architecture: missing, needs to include protocol. technical document needs to include
- Performance: blank, needs to be done

- Sequence diagrams: 
	- Logging in: has same levels not denoting a data flow, just a visual observation

- API: Mention API we are using in our project
	- GPT3 is hosted in Microsoft server and we are using specific token to access = API
	- Authentication through Gmail = proper API
	- Different parameters to an external link


*Excluding Django's functionality for GET/POST, using very low level

## Group Meeting 3:30pm-4:00pm

### Topics of discussion
- Haydar Meeting Outcome
- Planning Future Work
- Schedule w Amazon Client 

### Work Plan
FR Items:
- Need to make form submissions not route to a new page (Ec. home/formName needs to just refresh home)
- Add table to db for structuring new table information (GRANT)
- Create SQL in django to add new table to above table (GRANT)
- Login functionality - All facets (DYLAN)
- Write system errors and outputs to the UI (Anyone)
- GPT training (Francis)
- GPT adddition of location (WANT TO DO BUT WAS RECCOMENDED WE REMOVE, CREATE AS A REACH GOAL)
- Testing all components
    - File upload: many different TCP-DS sql files
    - GPT: test on those file structures and generate accuracy
    - Timing: time speed
    - Unit testing: create plan to do so


Documentation Items:
- Redo parts in Design document that were wrong according to notes from Haydar meeting, redo your parts under guideline of his reccomendations
- Clean up github majorly!

# **_JULY 6TH_**

## Class Prototype 2 Meeting 6:00-8:00pm

### TO DO

- Finalize DB

- Everyone have running structure of project

- Outline FR requirements

- Update github

- Update old documents

- Integrate the sign in and sign out features

- User login writing to database

- User login styled in conjunction with the rest of the project

- Data tables for output of functionality buttons

- Query outputs

- Style outputs

- Form resetting

- System messages

- *TCP-DS training for GPT3

- multi db training for TestAI