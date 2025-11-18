Password Manager

A simple C++ console application for storing and viewing password entries.
This project demonstrates clean code structure, file handling, and basic input validation.

Features

Save a password entry (service name + password)

Display all saved entries

Store data in a local text file

Simple and readable console interface


How It Works

1. The user selects an option from the menu.


2. The program writes to or reads from the passwords.txt file.


3. Each option is handled by a dedicated function for clarity and structure.



Project Structure
src/
   main.cpp
include/
passwords.txt (created at runtime)

Build & Run

Compile with any C++17+ compatible compiler:

g++ src/main.cpp -o PasswordManager
./PasswordManager

Future Improvements

Encrypting stored passwords

Editing and deleting entries

Custom storage paths via config

Basic UI improvements for readability


