Welcome to the Assignment-3 wiki!
# MS Access Database Creation and using SQL queries to return results
## Abstract
SQL queries can be used to pull specific data from tables in order to find patterns or certain occurounces. 

## Intro
In this wiki I will go over how I used MS Access to create a database file containing two tables and used queries within them.

##  What is the project about
Creating a database file and using SQL
##  Motivation
To get a better understanding of SQL and MS Access
##  Problem Statement
How can I use MS Access within database files to create queries. 

## Methodology
Gaining a better understanding of the SQL language 

# Results
## Creating a database file
I started off by creating a database file with two tables compromised of hypothetical customers and customers with issues with their orders. The customer table would give the customers ID Number, First Name, Last Name, Address, Age, Phone Number, Date of Birth, and State. The issue table would give the customer issue ticket numbers, their issue with the product, the customer support representative designated to help, the resolution, any notes, and the customers first name. 
![](https://raw.githubusercontent.com/austinskidmore/Assignment-3/main/Customer%20Table.PNG)
![](https://raw.githubusercontent.com/austinskidmore/Assignment-3/main/Issues%20Table.PNG)

## Using SQL code for queries
### Using a query to find issues within an area code
![](https://raw.githubusercontent.com/austinskidmore/Assignment-3/main/Area%20Code%20Issues.PNG)

I then created a query that pulled a customer based on if they lived within the 417 area code of Missouri. The query displays the customers name, phone number and state from the customer table and their issue with the product from the issue table. This example would allow to see what type of issues are occurring with a product within a certain region. 

## My SQL Code-
SELECT Customer.[First Name], Customer.[Phone Number], Customer.State, Issues_1.Issue
FROM Issues AS Issues_1 RIGHT JOIN Customer ON Issues_1.[First Name] = Customer.[First Name]
WHERE (((Customer.[Phone Number]) Like ("*417*")) AND ((Customer.State) In ("Missouri")));

### Finding Issue Tickets Opened By a Single Employee
![](https://raw.githubusercontent.com/austinskidmore/Assignment-3/main/Tickets%20Opened%20By%20Ricky.PNG)

This allowed to see all the support tickets opened by a single employee within the company. You would be displayed with all the support tickets opened by Ricky, the phone number of the customers, and how Ricky resolved the issue. This example of a query could be used to see how Ricky most often solved issues or to call customers to see if Ricky's customer service was satisfactory.

## MY SQL Code-
SELECT Issues.[Opened By], Customer.[Phone Number], Issues.Resolution
FROM Issues LEFT JOIN Customer ON Issues.[First Name] = Customer.[First Name]
WHERE (((Issues.[Opened By])="Ricky"));

### Unresolved Issue Tickets
My next entry allowed the database to pull all unresolved orders for further investigation. The SQL would display the customers name and phone number from the customer table and how the unresolved issue was plan to be resolved under the resolution section. 
![](https://raw.githubusercontent.com/austinskidmore/Assignment-3/main/Unresolved%20orders.PNG)

## My SQL Code-
SELECT Customer.[First Name], Issues.Resolution, Issues.Notes, Customer.[Phone Number]
FROM Issues LEFT JOIN Customer ON Issues.[First Name] = Customer.[First Name]
WHERE (((Issues.Notes)="Unresolved"));

### Wrong Order Issue Tickets
My last query pulled the info from the tables to allow the user to be given all of the wrong orders as well as the customers name and their order ID number. 

![](https://raw.githubusercontent.com/austinskidmore/Assignment-3/main/Wrong%20Orders.PNG)

## My SQL Code-
SELECT Customer.[First Name], Issues.Issue, Customer.ID
FROM Issues LEFT JOIN Customer ON Issues.[First Name] = Customer.[First Name]
WHERE (((Issues.Issue)="Wrong Order"));

# Conclusion 
I gained lots of knowledge on how to navigate MS Access and how to use SQL.

## Future Work
Get into more advanced queries and being able to better create the databases and tables within to do more advanced things. 







