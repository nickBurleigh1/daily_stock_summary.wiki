The artifact that I chose was the final project for CS-340 Client Server applications. This project uses HTTP request from a client computer to access a program hosted by a server. The application is Daily Stock Summary. It consists of a mongodb called stocks, and four python files. The python files function as the application interface to the data, allowing the user to perform many different types of queries and common CRUD operations against the database. A breakdown of the function of the files: 

* myService.py is an http post api for the application it handles the http request, and routes the URI’s to the correct python file and function 

* CrudMarket.py contains functions that define standard CRUD operations against the mongodb 

* DSS.py contains the search functions and user interface to perform more advance queries 

* TEST_crudMarket.py is a test suite file that tests CRUD operations of the application 

I include this project as it exemplifies software best practices. From the beginning of the project, I leveraged source control, via  github, creating a new branch per new feature. I included the test suite to ensure the program was behaving as expected. The operations are using try catch statements to provide exception handling. The project was designed using UML and other software design strategies. The application contains many examples of the manipulation of data structures via JSON. My enhancement is meant to build upon this by adding an example of using a sorting algorithm to the application. I believe I met the planned outcome as I added the bubble sort algorithm to the project. I gained more experience with manipulating JSON objects and how that relates to the processing performance of the final application. 
