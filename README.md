🎓 Education Management System
A menu-driven C++ console application for managing student records, built procedurally with persistent file storage.
Features
Add, display, search, update and delete student records
Rejects duplicate roll numbers
Stores records in students.txt
Uses a temporary file for updates and deletions
Concepts: structs, functions, file streams, exception handling, input validation
▶️ Build and Run
g++ -std=c++17 education_management_system.cpp -o education
./education
⚠️ Known Limitations
Manages student records only (roll number, name and course)
Closing the input stream (EOF) causes an endless loop
🚀 Future Improvements
Class-based redesign
Database storage
