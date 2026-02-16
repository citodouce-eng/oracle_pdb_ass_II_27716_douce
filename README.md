# oracle_pdb_ass_II_27716_douce
Assignment Oracle PDB - Student ID 27716
**Student:** Douce Cito Bisusa 
**Student ID:** 27716
**Date:**2026-02-16

 ## Overview of tasks 
 This assignment demonstrates practical understanding of Oracle Multitenant Architecture, creation , deletion of PDBs, user management , and OEM usage .

 ## Oracle environment used 
 - **Oracle Version:** Oracle Database 21c
 - **Environment :** Oracle SQL Developper
 - **Container Database (CDB)**: CDB$ROOT

   
## Task 1: Create a New Pluggable Database 
**PDB Name:** do_pdb_27716
**Username:** DOUCE_plsqlauca_27716
**Password:** auca123

### 1. Verify the container
SELECT SYS_CONTEXT( 'USERENV', 'CON_NAME')
FROM dual;

### 2. Create PDB 
CREATE PLUGGABLE DATABASE do_pdb_27716
ADMIN USER pdbadmin IDENTIFIED BY auca123
FILE_NAME_CONVERT = ('pdbseed', 'do_pdb_27716');

### 3. Open PDB 
ALTER PLUGGABLE DATABASE do_pdb_27716 OPEN;

### 4. Connect to the PDB
ALTER SESSION SET CONTAINER = do_pdb_27716;

### 5. Verify if I'm in the correct PDB
SELECT SYS_CONTEXT( 'USERENV', 'CON_NAME')
FROM dual;

### 6. Create user 
CREATE USER DOUCE_plsqlauca_27716
IDENTIFIED BY auca123;

GRANT CONNECT, RESOURCE TO DOUCE_plsqlauca_27716;
### 7. Save state and verify 
ALTER PLUGGABLE DATABASE SAVE STATE;
SHOW PDBS;


## Task 2 Create and Delete a Pluggable Database

### 1. Return to CDB root
ALTER SESSION SET CONTAINER = CDB$ROOT;
SELECT SYS_CONTEXT('USERENV','CON_NAME') FROM dual;

### 2.  Create temporary PDB
CREATE PLUGGABLE DATABASE do_to_delete_pdb_27716
  ADMIN USER pdbadmin IDENTIFIED BY auca123
  FILE_NAME_CONVERT = ('pdbseed', 'do_to_delete_pdb_27716');
  
  ### 3.  Open the PDB
ALTER PLUGGABLE DATABASE do_to_delete_pdb_27716 OPEN;

SHOW PDBS;


### 4.  Close the PDB before dropping
ALTER PLUGGABLE DATABASE do_to_delete_pdb_27716 CLOSE IMMEDIATE;

### 5.  Verify it's closed
SELECT name, open_mode FROM v$pdbs WHERE name = 'DO_TO_DELETE_PDB_27716';

### 6. Drop the Pdb
DROP PLUGGABLE DATABASE do_to_delete_pdb_27716 INCLUDING DATAFILES;

### 7. Verify deletion 
SHOW PDBS;


## Task 3 Oracle Enterprise Manager (OEM)

### Check EM Express port 

SELECT dbms_xdb_config.gethttpsport FROM dual;
