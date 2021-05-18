# SQL things that Bennie Swart looks out for in his final review

### Things to do/avoid:
1. Avoid: Double spaces in SQL code, except in insert / update statements, so as to align fields and values for easy reading

#### TIP: 
Notepad++, Find in current file :  set to regular expression and search for  [space][space]+

2. Avoid: No dropping of views or other objects
3. Do inserts / updates  - all fields in a single row.  
                      - values aligned to fields
Preferred format: 
```bash
INSERT INTO lysglb.cremstr(    entity    , hreknr,  naam, ktipe, taal ) ( SELECT
                               entity_uid, file_no, name, ktipe, language FROM(  
                          SELECT
                                    NEW.entity_uid, NEW.file_no, NEW.name, NEW.ktipe, NEW.language ,
                                             ...  anything else you might want to do
                                FROM ( SELECT NEW.* ) x 
                        ) x
                    ) RETURNING mainid INTO NEW.uid;
```

```bash
UPDATE lysglb.cremstr SET ( hreknr,  naam, ktipe, taal ) = (SELECT     
                            file_no, name, ktipe, language FROM
                            (SELECT  [whatever do need to do here]
                                FROM ( SELECT NEW.* ) x
                          )x
WHERE mainid = OLD.uid;
```         


### Abbreviations and terms:
1. no - for all numbers eg. patient_no
2. Temporary (plans to adress this in a seperate endpoint later):
       address1, address2, address3, postcode.   Add a prefix_ to make the type of address clear eg.  postal_addres1,postal_addres2,postal_addres2,postal_postcode
3. language - to indicate language preference etc
4. mobile_no, fixedline_no, fax_no  (with prefix_ if necessary eg. guarantor_fixedline_no )
5. UID vs ID:
      -  [descriptor]_uid - for fields that point to a primary key on another table, or the primary key on current view.
      -  [description]_id - for fields that point to another table, but form  part of a multi-key primay index (eg entity, creditor number on table lysglb.mpy)
6. fileno - for file numbers
7,  [descriptor]_acc for account'ish field eg. expense_acc, expense_acc_name, bank_acc_no





Tests:
1. No begin/commit/rollback
2. predefined savepoint



# Endpoints

### Example
github\goodxweb\src\backend\resource_example.sql


### Writing pattern in quantsolutions\goodxweb
1. github\goodxweb\src\backend\api\resource : create a .py file for the resource.  Copy the pattern of another resource file - the file contains very little code for most projects.
2.  github\goodxweb\src\oldbackend\db\init\db_diff - add your basic  resource file based on github\goodxweb\src\backend\resource_example.sql 
3.  Tests (file location will probably change shortly)
      3.1 Current Location : \github\goodxweb\tests\specs\sql_regression
      3.2 Write code to check whether the end-point is working, and end off with a SQL query, which the testing process will export when the automated test is run.  The result must be fairly generic. Save in a .SQL file with name in the format API.[topic].sql
      3.3 Create a .txt file with the same name as the SQL file, but with a .txt extension.  This file contains the model-result of the query with which the .SQL file end off. The testing process checks that this file and the file generated in the test match. If they don't the test is considered to have failed.


### Avoid / Do:
1. Avoid: No processing of data in end-point model (eg cud() functions ) - shift everything to underlying tables, else the program will not behave consistently inside and outside the model.
2. Avoid: Do not add updated_at to list of editable fields.  
3. Do: updated_by must be added (framework requirement, even though always updated by trigger )


### Considerations:
1. Adding specific fields to list so that security is managed at item level. 
2. Think carefully about which fields may be inserted /edited.


# Problems with Linux seeing text files as binary
This function removes the CR\LF and other undesirables:
```bash
 "dos2unix" tests/specs/sql_regression/api.creditor_turnover.sql
```




