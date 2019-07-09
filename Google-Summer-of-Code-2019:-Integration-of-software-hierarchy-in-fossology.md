#  Integration of software hierarchy in FOSSOlogy 

## Introduction
FOSSology is an open source license compliance software system and toolkit. As a toolkit, a user can run license, copyright and export control scans from the command line. Users files can be imported, stored and tracked in FOSSology for compliance workflow experience. License, Copyright, and export scanners are tools available in FOSSology to help with the user's compliance.
The FOSSology system is a combination of agent runs in series to perform a specific task. Fossology has several agents like unpacking, license analysis, Copyright, etc. Agents are used to performing analysis or management tasks related to anything in the database. Each agent in FOSSology performs one task. The proposed project is to create another agent for software heritage for searching through the software heritage archive. 

## Project Goals
- [x] Create an agent to integrate software heritage with Fossology
- [x] Run the fossology agent and get the data from software heritage
- [x] Store software heritage data in fossology database
- [ ] Show data in FOSSology file browser view

## Work Flow
 **First Evaluation**
 - [ ] Create Software Heritage Agent
    - [x] Talk to software heritage people
    - [x] Initiate the agent creation
    - [x] Agent functionality 
    - [x] Hash value calculation 
    - [X] Agent creation final step
    - [X] Testing and modification
    - [ ] Resolving issues related to agent
    - [ ] Pull request merging priority

 **Second Evaluation**
- [x] Run the software heritage agent and get the data from software heritage
- [x] Store software heritage data in fossology database
   - [x] Make the UI section of the agent
   - [x] Make the agent plugin to register it in the UI
   - [ ] Put a check to stop inserting redundant data
   - [ ] Insert the data in the license table
   - [ ] Put the URL in the conf file
   - [ ] pull request murging

 **Third Evaluation**
- [ ] Show data in fossology file browser view 

## Meetings

# Pull Requests
## Fossology branch
 - [#1370](https://github.com/fossology/fossology/pull/1370)
## My Fork 
 - [#2](https://github.com/sandipbhuyan/fossology/pull/2)
