# C Coding Challenge — Day 40 to Day 100

This package contains all 72 standalone C solutions from the website question bank, mapped to Days 40–100.
Each `.c` file uses the format `progN_dayXX.c` and includes the original exercise number and a short question statement in a comment. Files are organised into their corresponding `Day_XX` folders.

## Compile and run

Use GCC from the folder containing the source file:
```bash
gcc -std=c11 -Wall -Wextra prog1_day40.c -o solution
./solution
```
On Windows MinGW, run `solution.exe` instead of `./solution`.

## Input conventions

For array / matrix tasks, enter sizes first, followed by the values. For string tasks, enter the string on its own line. For two-string tasks, enter one string per line.

File-handling programs use files in their own Day folder:
- Q121 writes `info.txt`; Q122 reads `info.txt` (run Q121 first or create the file yourself).
- Q123 reads the supplied `sample.txt`.
- Q124 reads two filenames from standard input: source filename, then destination filename.
- Q125 reads a filename, then the line to append; `data.txt` is supplied as a starter file.
- Q126 reads a filename; `sample.txt` is supplied.
- Q127 reads `input.txt` and writes `output.txt`; `input.txt` is supplied.
- Q128 reads `text.txt`; Q129 reads `numbers.txt`; both are supplied.
- Q130 creates `students.txt`; Q147 creates `employee.dat`.

For Q133, enter a month abbreviation (JAN–DEC). For February, you can optionally add a year (e.g. `FEB 2024`) to get the leap-year-aware day count.
For Q136, enter an operation and two numbers, e.g. `ADD 10 20`.
For structure programs, names are read as single words (no spaces). Q150 reads the student record through a structure pointer and displays the data using `->`.

## Day and question index

| Day | Program file | Question | Exercise |
|---:|---|---:|---|
| 40 | `prog1_day40.c` | 79 | Perform diagonal traversal of a matrix. |
| 40 | `prog2_day40.c` | 80 | Multiply two matrices. |
| 41 | `prog1_day41.c` | 81 | Count characters in a string without using built-in length functions. |
| 41 | `prog2_day41.c` | 82 | Print each character of a string on a new line. |
| 42 | `prog1_day42.c` | 83 | Count vowels and consonants in a string. |
| 42 | `prog2_day42.c` | 84 | Convert a lowercase string to uppercase without using built-in functions. |
| 43 | `prog1_day43.c` | 85 | Reverse a string. |
| 43 | `prog2_day43.c` | 86 | Check if a string is a palindrome. |
| 44 | `prog1_day44.c` | 87 | Count spaces, digits, and special characters in a string. |
| 44 | `prog2_day44.c` | 88 | Replace spaces with hyphens in a string. |
| 45 | `prog1_day45.c` | 89 | Count frequency of a given character in a string. |
| 45 | `prog2_day45.c` | 90 | Toggle case of each character in a string. |
| 46 | `prog1_day46.c` | 91 | Remove all vowels from a string. |
| 46 | `prog2_day46.c` | 92 | Find the first repeating lowercase alphabet in a string. |
| 47 | `prog1_day47.c` | 93 | Check if two strings are anagrams of each other. |
| 47 | `prog2_day47.c` | 94 | Find the longest word in a sentence. |
| 48 | `prog1_day48.c` | 95 | Check if one string is a rotation of another. |
| 48 | `prog2_day48.c` | 96 | Reverse each word in a sentence without changing the word order. |
| 49 | `prog1_day49.c` | 97 | Print the initials of a name. |
| 49 | `prog2_day49.c` | 98 | Print initials of a name with the surname displayed in full. |
| 50 | `prog1_day50.c` | 99 | Change the date format from dd/04/yyyy to dd-Apr-yyyy. |
| 50 | `prog2_day50.c` | 100 | Print all sub-strings of a string. |
| 51 | `prog1_day51.c` | 101 | In a sorted array with duplicates, print the first and last occurrence indices of target; print -1 -1 if absent. |
| 52 | `prog1_day52.c` | 102 | In a sorted array, find the 0-based index of the first element greater than or equal to x; otherwise print -1. |
| 53 | `prog1_day53.c` | 103 | Find and print the leftmost pivot index where left and right sums are equal; otherwise print -1. |
| 54 | `prog1_day54.c` | 104 | Find pivot integer x where 1+...+x equals x+...+n; print -1 if none. |
| 55 | `prog1_day55.c` | 105 | Print the majority element that appears more than floor(n/2) times; print -1 if none. |
| 56 | `prog1_day56.c` | 106 | For each array element, print the nearest greater element to its right, or -1; use nested loops, not a stack. |
| 57 | `prog1_day57.c` | 107 | For each array element, print the nearest greater element to its left, or -1; use nested loops, not a stack. |
| 58 | `prog1_day58.c` | 108 | Print the product of all array elements except the element at the current index, without division. |
| 59 | `prog1_day59.c` | 109 | Find the maximum sum of all contiguous subarrays of size k. |
| 60 | `prog1_day60.c` | 110 | Find the maximum element in every contiguous subarray (window) of size k. |
| 61 | `prog1_day61.c` | 111 | Print the first negative integer in each window of size k; print 0 when a window has no negative value. |
| 62 | `prog1_day62.c` | 112 | Find the maximum sum of any contiguous subarray using Kadane's algorithm. |
| 63 | `prog1_day63.c` | 113 | Find the kth smallest element in an integer array. |
| 64 | `prog1_day64.c` | 114 | Find the length of the longest substring without repeating characters. |
| 65 | `prog1_day65.c` | 115 | Determine whether two lowercase strings are anagrams. |
| 66 | `prog1_day66.c` | 116 | Find two distinct indices whose values add to target; print the indices or -1 -1. |
| 67 | `prog1_day67.c` | 117 | Merge two sorted arrays into one sorted array. |
| 68 | `prog1_day68.c` | 118 | Find the missing number from the integers 0 through n, where the input array has n elements. |
| 69 | `prog1_day69.c` | 119 | Find the one repeated element in an integer array in one pass using a hash table. |
| 70 | `prog1_day70.c` | 120 | Take a string and change it to title case (capitalize the first letter of each word). |
| 71 | `prog1_day71.c` | 121 | Create info.txt, read a user's name and age, and write them using fprintf(). |
| 72 | `prog1_day72.c` | 122 | Open info.txt and print all its lines using fgets() until EOF. |
| 73 | `prog1_day73.c` | 123 | Read sample.txt and count total characters, words, and lines. |
| 74 | `prog1_day74.c` | 124 | Copy all content from a source file to a destination file using fgetc() and fputc(). |
| 75 | `prog1_day75.c` | 125 | Open an existing file in append mode and append a new line without overwriting its contents. |
| 76 | `prog1_day76.c` | 126 | Ask for a filename, check whether it exists, and display its contents if it can be opened. |
| 77 | `prog1_day77.c` | 127 | Read input.txt, convert lowercase letters to uppercase, and write the result to output.txt. |
| 78 | `prog1_day78.c` | 128 | Read text.txt and count vowels and consonants, ignoring digits and special characters. |
| 79 | `prog1_day79.c` | 129 | Read integers from numbers.txt and print their sum and average. |
| 80 | `prog1_day80.c` | 130 | Write multiple student records to students.txt using fprintf(), then read and display them using fscanf(). |
| 81 | `prog1_day81.c` | 131 | Create an enum for days Sunday to Saturday and print each day with its integer value. |
| 82 | `prog1_day82.c` | 132 | Define an enum for traffic lights and print Stop, Wait, or Go based on the entered value. |
| 83 | `prog1_day83.c` | 133 | Create an enum for months and print the number of days in the entered month (including leap years). |
| 84 | `prog1_day84.c` | 134 | Define enum values SUCCESS, FAILURE, and TIMEOUT and print the corresponding message. |
| 85 | `prog1_day85.c` | 135 | Assign explicit enum values starting from 10 and print them. |
| 86 | `prog1_day86.c` | 136 | Use enum menu choices ADD, SUBTRACT, MULTIPLY and perform the selected operation using switch. |
| 87 | `prog1_day87.c` | 137 | Create an enum for user roles ADMIN, USER, GUEST and display a message based on the role. |
| 88 | `prog1_day88.c` | 138 | Print enum names and integer values using a loop. |
| 89 | `prog1_day89.c` | 139 | Show that enum constants are stored as integer values by printing them. |
| 90 | `prog1_day90.c` | 140 | Define a struct containing an enum Gender and print the person's gender. |
| 91 | `prog1_day91.c` | 141 | Define a Student structure with name, roll_no, and marks; read and print one student's data. |
| 92 | `prog1_day92.c` | 142 | Store details of five students in an array of structures and print all records. |
| 93 | `prog1_day93.c` | 143 | Find and print the student with the highest marks. |
| 94 | `prog1_day94.c` | 144 | Write a function that accepts a Student structure as a parameter and prints its members. |
| 95 | `prog1_day95.c` | 145 | Return a structure containing the top student's details from a function. |
| 96 | `prog1_day96.c` | 146 | Create an Employee structure with a nested Date structure for joining date and print the details. |
| 97 | `prog1_day97.c` | 147 | Store employee data in a binary file using fwrite() and read it using fread(). |
| 98 | `prog1_day98.c` | 148 | Take two Student structures as input and check whether all their members are identical. |
| 99 | `prog1_day99.c` | 149 | Use malloc() to allocate Student structure memory dynamically and print the details. |
| 100 | `prog1_day100.c` | 150 | Use a pointer to a structure to modify and display data using the -> operator. |

## Notes

- Q120 follows the examples on the site, which capitalize the first letter of every word (title case).
- Q104 uses the mathematical identity for the pivot integer and prints `-1` when no integer pivot exists.
- Q119 uses a hash table to find the first repeated value in one pass on average.
- Q123 counts newline characters and also counts a final unterminated line.
- The supplied sample files are starter fixtures; change their contents to test other cases.

- Q123 follows the stated word/character definitions. The website sample string `Hello world\nThis is C programming` actually contains 33 characters and 6 words, although its displayed expected output says 31 characters and 5 words. The program reports the count from the actual file contents.

## Verification

All 72 standalone `.c` files were compiled with GCC using `-std=c11 -Wall -Wextra -Werror -O2`. `COMPILE_CHECK.txt` records this compile check. Use each source file separately; `ALL_SOLUTIONS.txt` is a convenient combined reading copy, not one compilable translation unit.
