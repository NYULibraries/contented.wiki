# Coversions

## Convert Script

Converting the spreadsheet content to the markdown files is done via the bundle exec rake of the functions of the convert script.

The convert script had to be made flexible in order to be changed by librarians. So the librarians have been given access to YAML files that contain the column names and the type of mark-down fields that those particular columns represent. It is mainly a kind of metadata and provides the code with the format of the spreadsheet and the formatting of the output YAML file.

## Markdown files

The Left part of the YAML file contains the column names and the other formatting of the YAML file. At the moment those columns have 3 types of values :-

1. Column Names :-  Column names are Same as in the spreadsheet. (the names are case-insensitive on both ends)
2. File Start & File End :- Those three dashes and a couple of line breaks at the start and end of Markdown File Headers (---).
3  New Line :- These are line breaks that are injected into the markdown files for no implementaion reasons but just to increase readability.

Note : All the names on the left side of the YAML file are unique. Even the new_line symbols have to be made unique by adding a different numerical after them.

## Markdown fields

The Right part of the YAML file contains the type of information that the column names or the right-side of the YAML provides. Type of information means the structure of information in the column :-

1. single :- Denotes just one value that is stringified. It is made into a string so that it can take a comment (#) as input as well.
2. list :- Denotes an array. In that Array every single element is stringified. The list elements are those which are preceded by a dash (-).
3. multi-line :- Denotes a multi-line line element. The element is broken into two seperate lines at the position of it's first comma (,) . At the moment it is just used for address.
4. instance :- Denotes an instance of an element. It is the an indented block in the YAML format.
5. block :- Denotes a paragraph or a block of text. It is stringified and it's title is a header. It does not reside in the YAML header.

Note : the block title have been harcoded to append the title if the column name is 'about'. So every sheet has an about column but departments and they are all appended with the title.


## Example of a Markdown with all it's types of fields

In the example below the the fields an there format are :

1. title   : single
2. address : multi-line
3. access  : list
4. links   : instance
5. about   : block


```
---

title: "Elmer Holmes Bobst Library"

address: >
  "70 Washington Square South
   New York, NY 10012"

access:
  - "Public"
  - "Staff"
  - "Students"
  - "Faculty"

links:
  Example: http://example.org
  Get Help: http://answers.nyu.edu/search.php?question=bobst

---

# About Elmer Holmes Bobst Library

"lorem Ipsum and loads of other crap"

```

## Spreadsheet Guidelines

Rules to be followed strictly :

1.) The links for the worksheets in the spreadsheet are hard-coded. That is the number of the worksheet is directly fed into the URL and hence the worsheets cannot be re-ordered. Thier name is irrelevant. For instance departments is in worksheet 2 and locations are in worksheet 4 and henceforth.

2.) The name of an element or the defining attribute of every worksheet is the 'title' column. At the moment every spreadsheet has a column. The name of the column 'title' must never be change and any other future spreadsheet must also have that column.

3.) No checks have been placed in the code to ignore the discrepancy between the config/conversion YAML's and the spreadsheet. So if a column is removed or renamed in the spreadsheet and the required change is not made in those config YAML files then the code will return an error and the execution will stop. This is where the non-techie needs to figure out there mistake and update the YAML files.
