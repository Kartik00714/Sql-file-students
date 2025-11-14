# Sql-file-students
📁 Students Database – Person Table

This repository contains a MySQL dump file that defines and populates a simple person table inside a students database.

📌 File Included

students_person.sql – A MySQL dump containing the schema and sample data for the person table. 

students_person

📄 Table: person

The SQL file creates a table named person with the following columns:

name — VARCHAR(30)

BDATE — INT

CREATE TABLE `person` (
  `name` varchar(30) DEFAULT NULL,
  `BDATE` int DEFAULT NULL
);


students_person

🧪 Sample Data

The table is populated with four records:

name	BDATE
Kartik	0
Shivam	0
Sujal	0
Prince	0

These entries come from the INSERT statement:

INSERT INTO `person` VALUES ('Kartik',0),('Shivam',0),('Sujal',0),('Prince',0);


students_person

🚀 How to Use
1. Import the SQL file

Use any MySQL tool (MySQL CLI, phpMyAdmin, Workbench):

mysql -u root -p students < students_person.sql

2. Verify the table
SELECT * FROM person;

🏗 MySQL Version

The dump was generated using:
MySQL 8.0.44 on Windows (x86_64).


students_person
