# GSoC Final Report: Integration of Software Heritage in [FOSSology](https://www.fossology.org/)
FOSSology is an open-source license compliance software system and toolkit. As a toolkit, a user can run license, copyright and export control scans from the command line. Users files can be imported, stored and tracked in FOSSology for compliance workflow experience. License, Copyright, and export scanners are tools available in FOSSology to help with the user's compliance.

The FOSSology system is a combination of agent runs in series to perform a specific task. Fossology has several agents like unpacking, license analysis, Copyright, etc. Agents are used to performing analysis or management tasks related to anything in the database. Each agent in [FOSSology](https://www.fossology.org/) performs one task.

In this project, I was working on an agent to integrate the [FOSSology](https://www.fossology.org/) in software Heritage. There were several steps to implement the feature. The total work is divided into four stages. The stages are dependent on each other and the total flow can be understood by the diagram as described below.

![Images Basic Work flow](https://i.ibb.co/nQ0J6YS/Google-Summer-of-Code-Project-Report.png)

**Basic Details**
- [Project Report](https://docs.google.com/document/d/1j_ttnXc_D-4CHZHl0jvSciwYWYIo7cAY1R7pzR5nq10/edit?usp=sharing) 
- [Workflow](https://github.com/sandipbhuyan/fossology/projects/1)
- [Wiki](https://github.com/sandipbhuyan/fossology/wiki)

As we have seen in the above picture I have gone through four stages to complete the project
- Calculate the hash values
- Database Schema creation for software heritage
- Agent creation and Data storing
- Display the fetched records
 
## Calculate the hash values
I was working on this section during my first evaluation. This section deals with the `sha256` calculation of a file. Previously when a package is being uploaded in fossology the `md5` and `sha1` values is being calculated for the files of the package and is being inserted into the `pfile` table by the ununpack agent(**which will run while uploading a package**). My job was to alter the table pfile to add a `pfile_sha256` column in it and  to calculate the `sha256` for each file and stored it in a new column in the same column.
