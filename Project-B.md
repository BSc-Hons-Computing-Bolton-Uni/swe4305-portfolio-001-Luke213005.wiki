Student Performance Management System - 
# Blackbox Test Cases

| Test Case ID | Test Scenario                    | Test Steps                                                                                   | Input Data                          | Expected Output                                      | Comments                           |
|--------------|-----------------------------------|---------------------------------------------------------------------------------------------|-------------------------------------|-----------------------------------------------------|------------------------------------|
| 01         | Add valid student                 | 1. Select 'Add Student' option<br>2. Enter valid ID and Name                                | Student ID: S001<br>Name: Luke Whitehead  | "Student added successfully."                      | Verifies correct student creation with valid data. |
| 02         | Add student with empty name       | 1. Select 'Add Student' option<br>2. Enter ID<br>3. Leave Name blank                        | Student ID: S002<br>Name: (blank)   | "Invalid input. Student name required."             | Ensures validation is enforced for empty names. |
| 03         | Display all modules               | 1. Select 'Display Modules' option                                                         | None                                | List of all modules displayed                       | Tests if the system can retrieve and show all modules. |
| 04         | Enroll student into module        | 1. Select 'Enroll Student' option<br>2. Enter valid Student ID and Module Code              | Student ID: S001<br>Module: CFT3301 | "Student enrolled into module successfully."        | Confirms enrollment functionality works for valid data. |
| 05         | Enroll with invalid student ID    | 1. Select 'Enroll Student' option<br>2. Enter invalid Student ID                            | Student ID: XXX<br>Module: CFT3301  | "Invalid student or module."                        | Verifies system rejects invalid student IDs. |
| 06         | Enroll in non-existent module     | 1. Select 'Enroll Student' option<br>2. Enter invalid Module Code                           | Student ID: S001<br>Module: XYZ123  | "Invalid student or module."                        | Ensures the system checks module validity during enrollment. |
| 07         | Input valid mark for student      | 1. Select 'Input Mark' option<br>2. Enter valid Student ID, Module Code, and Mark            | Student ID: S001<br>Module: CFT3301<br>Mark: 85 | "Mark updated successfully." | Confirms system accepts valid marks within range. |
| 08         | Input invalid mark (over 100)     | 1. Select 'Input Mark' option<br>2. Enter mark > 100                                         | Student ID: S001<br>Module: CFT3301<br>Mark: 150 | "Invalid input. Please enter a mark between 0 and 100." | Tests mark validation to reject out-of-bound values. |
| 09         | View student transcript (exists)  | 1. Select 'View Transcript' option<br>2. Enter valid Student ID                             | Student ID: S001                    | Transcript showing enrolled modules, marks, grades | Checks if the correct transcript is generated. |
| 10         | View transcript for non-existent student | 1. Select 'View Transcript' option<br>2. Enter invalid Student ID                         | Student ID: ZZZ                     | "Student not found."                               | Verifies system handles missing student records gracefully. |
| 11         | Exit the system                   | 1. Select 'Exit' option                                                                     | None                                | Application exits gracefully with "Exiting..." message | Ensures application closes cleanly without errors. |

Test 1 - Add valid student 
![Test 1](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Test%201%20Output%20.png)

Test 2 - Add student with empty name 
![Test 2](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Test%202%20Output.png)

Test 3 -  Display all modules
![Test 3](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Test%203%20Output.png)

Test 4 - Enroll student into module 
![Test 4](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Test%204%20Output.png)

Test 5 - Enroll with invalid student ID
![Test 5](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Test%205%20Output.png)

Test 6 - Enroll in non-existent module
![Test 6](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Test%206%20Output.png)

Test 7 -  Input valid mark for student
![Test 7](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Test%207%20Output.png)

Test 8 - Input invalid mark (over 100)
![Test 8](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Test%208%20Output.png)

Test 9 - View student transcript (exists)
![Test 9](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Test%209%20Output.png)

Test 10 -  View transcript for non-existent student 
![Test 10](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Test%2010%20Ouput.png)

Test 11 - Exit the system 
![Test 11](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Test%2011%20Output.png)

# Unit Testing
What Is Tested
Module Test - getModuleCode - getModuleName - isCore - testToString

Module Test Code 
![Module Code](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Unit%20Testing%20Module%20Code.png)

Module Test Output
![Module Code Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Unit%20Testing%20Module%20Test.png)

What Is Tested
Module Manager Test - addModule - getModule - displayModules

Module Manager Test Code
![Module Manager Code ](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Unit%20Testing%20Module%20Manager%20Code.png)

Module Manager Test Output
![Module Manager Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Unit%20Testing%20Module%20Manager%20Test.png)

What Is Tested
Student Test - addModule - setMark - getMarks - getGrade - displayTranscript

Student Test Code
![Student Code](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Unit%20Testing%20Student%20Code.png)

Student Test Output
![Student Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Unit%20Testing%20Student%20Output.png)

What Is Tested
Student Manager Test

Student Manager Code
![Student Manager Code](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Unit%20Testing%20Student%20Manager%20Code.png)

Student Manager Output
![Student Manager Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Unit%20Testing%20Student%20Manager%20Output.png)


# Use Case Diagram
![Use-Case Diagram](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/Use%20Case%20Diagram.png)

# UML Class Diagram
![UML Class Diagram](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectB/UML%20Class%20Diagram%20-%20Student%20Performance%20Management%20System.png)

# Video - Project B
https://youtu.be/4NklusJxUws