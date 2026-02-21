# oracle_pdb_ass_II_27635_Pacifique


## 1. Overview of Tasks

This project involved completing three Oracle Database administration
tasks focusing on Pluggable Databases (PDBs) and Oracle Enterprise
Manager (OEM). Each task required the creation, management, and
validation of database environments following specific naming
conventions provided by the instructor. The tasks completed were:

1.  **Task 1 -- Create a New Pluggable Database (PDB)**
2.  **Task 2 -- Create and Delete a Temporary PDB**
3.  **Task 3 -- Access and Validate Oracle Enterprise Manager (OEM)**

These tasks helped build foundational skills in Oracle database
administration, container database architecture, and environment
monitoring through OEM.

## 2. Oracle Environment Used

The following Oracle environment was used for this assignment:

-   **Oracle Database Version:** 19c (or version installed)
-   **Architecture:** Multitenant with CDB and PDBs
-   **Tools Used:**
    -   SQL\*Plus / SQL Developer
    -   Oracle Enterprise Manager Database Express
-   **Operating System:** Windows / Linux / macOS (select applicable)

## 3. Explanation of Each Task

### Task 1: Create a New Pluggable Database

-   Created PDB: `pa_pdb_27635`
-   Created user: `pacifique_plsqlauca_27635`
-   Assigned password and verified PDB status

### Task 2: Create and Delete a Temporary PDB

-   Created temporary PDB: `pa_to_delete_pdb_27635`
-   Verified its existence
-   Closed and dropped the PDB completely
-   Confirmed removal using `DBA_PDBS`

### Task 3: Oracle Enterprise Manager (OEM)

-   Accessed OEM at: `https://localhost:5500/em`
-   Verified Oracle environment, PDBs, and user visibility
-   Captured dashboard screenshot as evidence

## 4. Challenges Faced and How They Were Solved

### Challenge 1: OEM Login Issues

-   Solved by verifying running services and correct port (`5500`)

### Challenge 2: PDB Not Opening

-   Solved by executing: `ALTER PLUGGABLE DATABASE ... OPEN`

### Challenge 3: FILE_NAME_CONVERT Errors

-   Solved by correcting Oracle data file directory paths

## 5. Integrity Statement

I hereby declare that this work is my own and was completed by me for
this course. Any assistance received has been acknowledged, and no
unauthorized help was used.

**Name:** Pacifique\
**Student ID:** 27635\
**Date:** (Insert date)
