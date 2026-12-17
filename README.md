# Student 24 - FSD-II Practical Exam

## Program 1 (E04): Student Marks and Grade Calculator Using JSP

Folder: `Student24_P1`

Create a JSP application that accepts a student's name, roll number and marks in five subjects. Calculate total marks, percentage and grade using a clearly stated grading scale. Display the subject-wise marks and result in a formatted page. Validate missing, non-numeric and out-of-range marks, and show a useful error message instead of a server error.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H04): Hospital Patient, Doctor and Appointment System Using JDBC DAO

Folder: `Student24_P2`

Create a Java console application for hospital administration using JDBC and the DAO pattern. Define Patient, Doctor and Appointment model classes with corresponding DAO classes. Support adding/listing patients and doctors, booking an appointment between existing patient and doctor records, searching patients by ID, and listing appointments for a selected patient. Store data in MySQL with suitable primary/foreign keys, use PreparedStatement, validate references and prevent invalid bookings. Demonstrate the complete workflow through a menu-driven main() method; no GUI is required.

Console app: open the folder in IntelliJ as a Maven project and run the class that has `main()`.

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.
