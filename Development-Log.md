# Dev Log
## Sept 23rd
### Phase 2 start at 11:59
Gannon created the project and setup the project and Git repository, added the ANTLR library. 

## Sept 24th
Gannon outlined basic grammar and added JUnit jar for unit testing.

## Sept 27th
Neil worked on implementing the full grammar and pushed batch 0. Gannon cleaned out unnecessary files from project repository. Gannon created Main and implemented file parsing. Gannon created outline for DBMS and SQLBaseListener classes. Gannon also added ParserTests for unit testing the parse tree. 

## Sept 28th
Neil pushed updated grammar up to Batch 5.

## Sept 29th
Neil pushed the completed grammar. Gannon removed unnecessary files and updated SQLBaseListener and Dbms with objects and unit tests. Trevor added basic tree structure to Dbms. Gannon also created outlines for ShuntingYard and Condition classes. 

## Sept 30th
Neil created a document to check progress. Trevor created createTable, insertFromRelation and insertFromValues functions in Dbms. Gannon merged branches and added documentation in Dbms. 

## Oct 1st
Trevor created union, rename and product. Gannon refactored Dbms for easier usage. 

## Oct 2nd
Gannon fixed merge conflicts and added unit tests for Dbms. Trevor added documentation and merged. Neil worked on ShuntingYard to implement post-fix stack. 

## Oct 3rd
Trevor developed psuedocode for the Condition object and for the evaluate function in ShuntingYard.  Neil pushed fixed ShuntingYard. Gannon implemented the skeleton code for Condition in ShuntingYard. Neil also updated grammar by adding new lexer rules for shunting yard.

## Oct 4th
### Final day of Phase 2
Gannon and Neil implemented Condition object for shunting yard algorithm. Neil added new lexer rules for parentheses. Full team worked on unit testing and debugging delete, product, difference, update, show functions. Trevor fixed insert from relation. Neil & Gannon wrote the development log. 

## Oct 7th
Neil updated the grammar to allow for white space in more places. Gannon worked on fixing the Condition object creation/parsing.

## Oct 8th
Gannon updated the BaseListener for the updated grammar and fixed the Condition object creation/parsing. Gannon also added more tests for insertFromRelation & delete. Gannon also fixed product modify table2's attribute indices by adding a copy constructor to Attribute.

## Oct 9th 
Phase 2 demo completed. Team meeting to discuss phase 3 deliverables. Henry and Neil will work on the front end development and Gannon and Trevor will work on the back end. Gannon added large data files to Github using LFT under scraper.inputs. 

## Oct 10th 
Neil drew mockup for the GUI design and began implementation. Gannon developed functionality to convert tables into .JSON formatted output. Planning/psuedocode for how queries are handled is developed. 

## Oct 11th
Gannon and Trevor discussed what tables needed to contain. Gannon outlined DataLoader for scraping. Neil and Henry designed the skeleton of the GUI.

## Oct 13th
Trevor wrote pseudocode for queries. Gannon wrote SqlExecutor for running Sql and implemented loading the Movies and Credits files into Table in the DataLoader class. Trevor also refactored TableRootNode to store Attributes as a HashMap from a List. Gannon implemented open and close Dbms functions. Neil wrote the basic GUI outline.

## Oct 14th
Gannon implemented passing arguments to custom SQL files. Henry made fixes to the GUI outline and began implementing listeners for queries — completed TypeCast listener. Henry also implemented the GUI input and output text field getters and setters for the TypeCast function.

## Oct 15th 
Henry added and tested GUI action listeners and input text field getters and setters for all the remaining query functions. Neil and Henry began improving the GUI design. Neil outlined the final project report. Gannon implemented CoverRoles query.

## Oct 16th
Gannon worked on project report. Neil refactored and added connectivity for the CoverRoles and BestAndWorst query to the GUI.

## Oct 17th 
Trevor finished the typecastingQuery and constellationOfCoStarsQuery functions. Neil added connectivity for both queries to the GUI. Henry redesigned the GUI for improved aesthetics. Gannon, Trevor and Henry worked on the report. Gannon did extra testing and miscellaneous fixes. 

## Team member contributions
- **Neil**: Developed the grammar, ShuntingYard algorithm, GUI and authored development log. 
- **Gannon**: Setup project & git repository, developed entirety of SqlBaseListener & Main, outlined major classes(IDbms/Dbms, Types, test classes), organized & reviewed major structural changes/additions(TableRootNode, RowNode, Attribute). Implemented converting ShuntingYard stack to Condition object. Implemented Update & Delete in Dbms. Authored development log. 
- **Henry**: Implemented Show and GUI, and contributed to the development log.
- **Trevor**: Implemented CreateTable, Insert From Relation & Value, Select, Product, Difference, Union, Projection. Outline Condition object & evaluate function. Created Attribute, TableRootNode, RowNode. Implemented costar and typecasting queries.