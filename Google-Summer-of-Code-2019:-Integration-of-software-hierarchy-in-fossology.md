#  Integration of software hierarchy in FOSSOlogy 

## Introduction
FOSSology is an open source license compliance software system and toolkit. As a toolkit, a user can run license, copyright and export control scans from the command line. Users files can be imported, stored and tracked in FOSSology for compliance workflow experience. License, Copyright, and export scanners are tools available in FOSSology to help with the user's compliance.
The FOSSology system is a combination of agent runs in series to perform a specific task. Fossology has several agents like unpacking, license analysis, Copyright, etc. Agents are used to performing analysis or management tasks related to anything in the database. Each agent in FOSSology performs one task. The proposed project is to create another agent for software heritage for searching through the software heritage archive. 

## Changes till now
- Calculate the SHA256 value of each file
- Create the software heritage agent
- Register the agent in software fossology(UI section of the software heritage)
- Fetching the data from software heritage and storing it in fossology DB
- Show the data in various license list page
- Show the origin details in the File info page
- Put check to insert redundant data

## Project Goals
- [x] Create an agent to integrate software heritage with Fossology
- [x] Run the fossology agent and get the data from software heritage
- [x] Store software heritage data in fossology database
- [ ] Show data in FOSSology file browser view

## Work Flow
 **First Evaluation**
 - [x] Create Software Heritage Agent
    - [x] Talk to software heritage people
    - [x] Initiate the agent creation
    - [x] Agent functionality 
    - [x] Hash value calculation 
    - [X] Agent creation final step
    - [X] Testing and modification
    - [x] Resolving issues related to agent
    - [x] Pull request merging priority

 **Second Evaluation**
- [x] Run the software heritage agent and get the data from software heritage
- [x] Store software heritage data in fossology database
   - [x] Make the UI section of the agent
   - [x] Make the agent plugin to register it in the UI
   - [x] Put a check to stop inserting redundant data
   - [x] Insert the data in the license table
   - [x] Put the URL in the conf file
   - [ ] pull request murging

 **Third Evaluation**
- [ ] Show data in fossology file browser view 
# Pull Requests
## Fossology branch
 - [#1370](https://github.com/fossology/fossology/pull/1370)
 - [#1401](https://github.com/fossology/fossology/pull/1401)
## Fork
 - [#3](https://github.com/sandipbhuyan/fossology/pull/3)
## Chages Piture
- Licese Page view
![License page view](https://www.dropbox.com/s/5i3pmdzjmtn32a9/Screenshot%20from%202019-07-23%2019-02-58.png?dl=0)
- Upload Page View
![Upload Page Agent apply](https://www.dropbox.com/s/td49imxthj11wxf/Screenshot%20from%202019-07-23%2019-01-39.png?dl=0)
- Agent Schduling page
![https://www.dropbox.com/s/5xwu6pi8oeexklu/Screenshot%20from%202019-07-23%2019-00-19.png?dl=0](https://www.dropbox.com/s/5xwu6pi8oeexklu/Screenshot%20from%202019-07-23%2019-00-19.png?dl=0)
- Fie Info Page
![Info page origin show](https://www.dropbox.com/s/xj0onsudpzm5ujp/Screenshot%20from%202019-07-23%2018-50-08.png?dl=0)
