# Phone Book Management System
### Contact Management in C | Singly Linked List | File Handling

![Language](https://img.shields.io/badge/Language-C-blue)
![Data Structure](https://img.shields.io/badge/Data%20Structure-Singly%20Linked%20List-orange)
![Storage](https://img.shields.io/badge/Storage-Text%20File-green)
![Platform](https://img.shields.io/badge/Platform-Command%20Line-lightgrey)

A menu-driven **Phone Book Management System** developed in C. The application stores contact records in a singly linked list during execution and uses a text file (`database.txt`) for persistence between runs.

## Features

- Create a contact with a name and up to five phone numbers.
- Add optional email address and postal address.
- Display all stored contacts.
- Search contacts by name or phone number.
- Edit a contact's name, phone number, email or address.
- Delete a contact by name.
- Detect duplicate contact names and phone numbers during creation.
- Load records from `database.txt` at start-up and save changes to the file.

## System Block Diagram

The application is organized around a menu-driven main program. The main module calls the relevant contact-management function, which operates on the shared linked-list head pointer. File handling loads records into memory and writes the current list to persistent storage.

```mermaid
flowchart TD
    USER[User]
    MENU[Main Menu - main.c]
    LIST[(Singly Linked List<br/>head pointer)]
    CREATE[Create Contact]
    PRINT[Display Contacts]
    FIND[Search Contact]
    EDIT[Edit Contact]
    DELETE[Delete Contact]
    DUP[Duplicate Validation]
    LOAD[Load Contacts]
    SAVE[Save Contacts]
    DB[(database.txt)]

    USER --> MENU
    MENU --> CREATE
    MENU --> PRINT
    MENU --> FIND
    MENU --> EDIT
    MENU --> DELETE
    MENU --> SAVE
    CREATE --> DUP
    DUP -->|Valid| LIST
    PRINT <--> LIST
    FIND <--> LIST
    EDIT <--> LIST
    DELETE <--> LIST
    CREATE --> DB
    EDIT --> SAVE
    DELETE --> SAVE
    SAVE --> LIST
    SAVE --> DB
    DB --> LOAD
    LOAD --> LIST
```

## Program Workflow

1. The program starts and calls `load_contacts()`.
2. Existing records are read from `database.txt` and loaded into the linked list.
3. The main menu waits for the user's operation.
4. The selected function creates, displays, searches, edits or deletes contact records.
5. Create operations check for duplicate names and phone numbers.
6. Save, edit and delete operations write the current linked-list contents to `database.txt`.
7. The application exits when the user selects `Q`.

## Project Structure

C source files and the shared header are grouped into separate folders. Each C module remains an independent file.

```text
PhoneBook-Management-System/
├── C_Files/
│   ├── main.c
│   ├── create1.c
│   ├── delete.c
│   ├── duplicate.c
│   ├── edit.c
│   ├── file_handler.c
│   ├── find.c
│   ├── print.c
│   └── save.c
├── Header_Files/
│   └── contact.h
├── database.txt       # Created/used at runtime
└── README.md
```

## Build and Run

### Requirements

- GCC or another C11-compatible compiler
- Terminal or command prompt

### Clone the repository

```bash
git clone https://github.com/Sarma-Doranala/PhoneBook-Management-System.git
cd PhoneBook-Management-System
```

### Compile

Run this command from the repository root:

```bash
gcc -std=c11 -Wall -Wextra -I Header_Files C_Files/main.c C_Files/create1.c C_Files/delete.c C_Files/duplicate.c C_Files/edit.c C_Files/file_handler.c C_Files/find.c C_Files/print.c C_Files/save.c -o phonebook
```

### Execute

Linux / macOS:
```bash
./phonebook
```

Windows (MinGW):
```bash
phonebook.exe
```

The application expects `database.txt` in the current working directory. If it does not exist, the program starts with an empty contact list; create/save contacts to populate it.

## Menu Options

| Option | Operation |
|---|---|
| `C` | Create a new contact |
| `P` | Print all contacts |
| `D` | Delete a contact |
| `F` | Find by name or phone number |
| `E` | Edit a contact |
| `S` | Save contacts |
| `Q` | Quit the application |

Both uppercase and lowercase options are accepted.

## Contact Data Structure

Each contact stores:

| Field | Description |
|---|---|
| `name[100]` | Contact name |
| `phone_number[5][20]` | Up to five phone numbers |
| `count` | Number of phone numbers stored |
| `email[100]` | Optional email address |
| `address[200]` | Optional postal address |

Each linked-list node contains one `contact` structure and a pointer to the next node.

## Concepts Demonstrated

- Structures and typedefs
- Pointers and singly linked lists
- Dynamic memory allocation using `malloc()` and `free()`
- String handling with `strcmp()`, `strcpy()`, `strlen()` and related functions
- File operations using `fopen()`, `fgets()`, `fprintf()` and `fclose()`
- Modular programming across multiple C source files
- Searching, editing, insertion and deletion in a linked list

## Notes and Future Improvements

- Use bounded input functions to prevent buffer overflows.
- Improve the file format so names and addresses containing spaces are parsed reliably.
- Validate phone numbers and email addresses.
- Save automatically before quitting and handle save failures.
- Add unit tests for linked-list operations and file loading/saving.
- Improve duplicate checks when editing an existing contact.

## Author

**Doranala Sathwik Sarma**  
GitHub: [@Sarma-Doranala](https://github.com/Sarma-Doranala)
