# Phone Book Management System

A menu-driven contact manager written in **C**. It stores contacts in a singly linked list and uses a text file for persistence between runs.

## Features

- Create contacts with a name, up to five phone numbers, and optional email and address.
- Search, edit, delete, and display contacts.
- Check for duplicate contact names and phone numbers.
- Load and save contact records using file handling and `database.txt`.

## Concepts demonstrated

- Structures, pointers, and singly linked lists
- Dynamic memory allocation (`malloc` / `free`)
- String handling and modular C programming
- File handling for persistent storage

## Project structure

```text
PhoneBook-Management-System/
├── contact.h
├── main.c
├── create1.c
├── delete.c
├── duplicate.c
├── edit.c
├── file_handler.c
├── find.c
├── print.c
├── save.c
└── README.md
```

`database.txt` is used at runtime in the program's working directory.

## Requirements

- GCC or another C11-compatible compiler
- Terminal or command prompt

## Build and run

```bash
git clone https://github.com/Sarma-Doranala/PhoneBook-Management-System.git
cd PhoneBook-Management-System
gcc -std=c11 -Wall -Wextra main.c create1.c delete.c duplicate.c edit.c file_handler.c find.c print.c save.c -o phonebook
./phonebook
```

On Windows, run `phonebook.exe` after compiling with MinGW.

## Menu options

| Option | Operation |
| --- | --- |
| `C` | Create a contact |
| `P` | Print contacts |
| `D` | Delete a contact |
| `F` | Find a contact |
| `E` | Edit a contact |
| `S` | Save contacts |
| `Q` | Quit |

Options are accepted in uppercase or lowercase.

## Notes and possible improvements

This is a command-line learning project that stores records in a plain-text file. Potential improvements include safer bounded input, stronger handling of spaces and special characters in stored fields, automated tests, and clearer file-I/O error reporting.

## Author

Doranala Sathwik Sarma
