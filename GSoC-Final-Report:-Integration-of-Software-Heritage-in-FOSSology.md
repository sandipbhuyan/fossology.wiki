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
I was working on this section during my first evaluation. This section deals with the `sha256` calculation of a file. Previously when a package is being uploaded in fossology the `md5` and `sha1` values are being calculated for the files of the package and is being inserted into the `pfile` table by the ununpack agent(**which will run while uploading a package**). My job was to alter the table pfile to add a `pfile_sha256` column in it and to calculate the `sha256` for each file and stored it in a new column in the same column. The development phases contain several lines of code changes and database schema alteration along with migration commands to run on the existing data in databases. In `pfile` table of the database, I have added one column named `pfile_sha256`. The structure of the column is:-
```
|column           | Type          |
|pfile_sha256     | character(64) |
```
The code for calculating hash values can be found at `utils.c` file of `unpack agent` and the process it does is similar to the code what is being shown bellow
```
    snprintf(command, PATH_MAX + 13, "sha256sum '%s'", CI->Source);
    FILE* file = popen(command, "r");
    if (file != (FILE*) NULL)
    {
      read = fscanf(file, "%64s", SHA256);
      retcode = WEXITSTATUS(pclose(file));
    }
    if (file == (FILE*) NULL || retcode != 0 || read != 1)
    {
      LOG_FATAL("Unable to calculate SHA256 of %s\n", CI->Source);
      SafeExit(56);
    }
```
The `SHA256` is required to get the value from software heritage.
#### Commits
- [#d364193](https://github.com/fossology/fossology/commit/d3641939e358500ddc21eedca00b70bceb919fb5)
## Database Schema Creation for Software Heritage
I was working on this feature on my second evaluation. It deals with the schema creation to store software heritage data. The data fetched from [Software Heritage]() is going to save in a table named `software_heritage` table. I and Mentors decided to store two types of data(`origin` and `license`) from [software heritage]() archive along with two more columns(`primary key` and `pfile_fk`). The mote is to relate each pfile data with software heritage table. The table structure can be seen as:-
** Table Structure **

|        Column      |  Type  |                           Modifiers                           |
|--------------------|:------:|--------------------------------------------------------------:|
|Software_heritage_pk| integer| not null default nextval('software_heritage_pk_seq'::regclass)|
|Pfile_fk            | integer| not null                                                      | 
|License             | text   |                                                               |
|Origin              | text   |                                                               |
```
Foreign-key constraints:
    "software_heritage_pfile_fk_fkey" FOREIGN KEY (pfile_fk) REFERENCES pfile(pfile_pk) ON DELETE CASCADE
```
As you can see here the primary key is `software_heritage_pk`, `pfile_fk` is the foreign key and other two columns `license` and `origin` holds the records from the software heritage. 
#### Commits
- [#b807e4](https://github.com/fossology/fossology/pull/1401/commits/b807e4495356061b753918bb67cf25a724635182)
## Creating Software Heritage Agent
This one is the most exciting and the heart of my project. I was working on this section during my second evaluation of GSoC. This feature includes calling the API all the features that the agent is going to perform and various sections like
- Redundancy check feature
- API calling feature
- Storing the value in Software Heritage Table
- Inserting the License Info in `license_file` table.
- Registering the agent.
- Basic Visualization of the data
Let's discuss in a brief about all the things:
