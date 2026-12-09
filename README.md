# Address Book Management System

## Project Overview

Developed a C-based Address Book Management System to efficiently store, manage, search, and retrieve contact information. The application provides CRUD (Create, Read, Update, Delete) operations to manage contact details such as name, phone number, and email address. Implemented structures, pointers, modular programming, and file handling to maintain contact records permanently using a CSV file.

## Technologies Used

- Advanced C Programming
- Structures and Pointers
- File Handling
- String Manipulation
- Modular Programming
- Linux
- Makefile

## Features

- **Create Contact:** Add new contact details, including name, phone number, and email address.
- **Search Contact:** Search for contacts using name, phone number, or email address.
- **Edit Contact:** Modify existing contact information.
- **Delete Contact:** Remove unwanted contact records.
- **List Contacts:** Display all saved contacts in a structured format.
- **File Storage:** Save contact information permanently in a CSV file.
- **Load Contacts:** Retrieve previously saved contact information when the application starts.
- **Input Handling:** Accept names containing spaces.

## Key Challenges & Learnings

- Implementing CRUD operations to manage contact records efficiently.
- Using structures to organize contact details into a single data structure.
- Applying pointers to pass and modify Address Book data across different functions.
- Implementing file handling operations using `fopen()`, `fprintf()`, `fscanf()`, and `fclose()`.
- Developing search functionality using `strcmp()` to compare contact information.
- Managing contact records using arrays of structures.
- Implementing database persistence through CSV file storage and retrieval.
- Organizing code into multiple source and header files to improve modularity, readability, and maintainability.
- Using Makefile to automate compilation and project management.

## Project Structure

```text
Address-Book/
│
├── main.c
├── contact.c
├── contact.h
│
├── file.c
├── file.h
│
├── populate.c
├── populate.h
│
├── Makefile
└── contact.csv
```

## Compilation

Compile the project using Makefile:

```bash
make
```

## Execution

Run the application:

```bash
./address_book
```

## Application Menu

```text
Address Book Menu:
1. Create contact
2. Search contact
3. Edit contact
4. Delete contact
5. List all contacts
6. Save and Exit
```

## Project Outcome

Successfully developed an Address Book Management System using Advanced C programming concepts, gaining practical experience in structures, pointers, file operations, string manipulation, modular programming, and Linux-based application development.

## Author

Shivaraj Yechhi
