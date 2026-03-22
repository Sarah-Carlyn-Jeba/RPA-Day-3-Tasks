🤖 RPA –DAY 3 TASKS: Files & Folders and String Manipulation Tasks (UiPath Studio)

📌 Overview

This repository contains multiple UiPath Studio workflows focused on file system automation and string manipulation techniques.
These workflows demonstrate essential RPA capabilities such as folder handling, file filtering, text processing, and basic data cleaning.

Each task is created as an independent workflow to ensure modularity, clarity, and ease of understanding.

🧠 Objectives

   Automate file and folder operations

   Work with dynamic paths and date-based folder creation

   Filter, count, and identify files within directories

   Perform string manipulation operations

   Extract, transform, and format text

   Practice clean workflow structuring and variable usage

⚙️ Processes Description

📁 Files & Folders Workflows

1️⃣ Create a Dynamic Folder Using Today’s Date

Description:

Creates a new folder whose name is automatically generated using the current date.

Implementation Details:

Uses date-based formatting for folder names

Folder path is dynamically generated

Creates a new folder using Create Folder activity

Output:
A new folder with today’s date appears in the specified directory.

2️⃣ Filter Files by Specific Extension

Description:

Retrieves only files of a particular type from a folder (e.g., .xlsx, .pdf).

Implementation Details:

Uses For Each File in Folder activity

Filters files based on extension

Selected files can be processed or displayed

Output:
Only the files matching the required extension are listed or processed.

3️⃣ Get the Latest File From a Folder

Description:

Finds and returns the most recently modified file in a directory.

Implementation Details:

Iterates through all files

Compares last-modified timestamps

Identifies the latest file and stores the result

Output:
Name or path of the newest file in the folder.

4️⃣ Check if a Folder is Empty / Count Files

Description:

Determines whether a folder contains files and returns the file count.

Implementation Details:

Loops through folder contents

Increments a counter for each file

Uses conditional checks to determine if folder is empty

Output:
Either “Folder is empty” or “Number of files: X”.

5️⃣ Zip and Unzip Files

Description:

Compresses files into a ZIP archive and extracts ZIP files into a destination folder.

Implementation Details:

Uses Compress/Zip and Extract/Unzip activities

Takes input folder and output location

Supports both compression and extraction workflows

Output:
Created ZIP file or extracted folder content.

🔤 String Manipulation Workflows

6️⃣ Extract First Five Characters

Description:

Takes any input string and returns only the first five characters.

Implementation Details:

Uses substring extraction activity

Input text is trimmed to five characters

Output:
Displays the extracted substring.

7️⃣ Check if a Message Contains a Specific Word

Description:

Verifies if a keyword (e.g., “urgent”) exists in a given message.

Implementation Details:

Uses If condition with string contains check

Shows message depending on results

Output:
“Word found” or “Word not found”.

8️⃣ Convert Any Name to Uppercase

Description:

Transforms any given name into uppercase formatting.

Implementation Details:

Uses string-uppercase conversion property

Stores the updated text in a variable

Output:
Displays the uppercase name.

9️⃣ Split a Sentence Into Words

Description:

Breaks a sentence into individual words.

Implementation Details:

Uses Split Text activity

Separator chosen as space

Result stored as array or list of words

Output:
A list of words displayed or used in processing.

🔟 Combine Words Into a Single Sentence

Description:

Reconstructs a sentence from a list of words.

Implementation Details:

Uses Join String activity

Separator used: space

Produces final sentence

Output:
Displays the combined sentence.

1️⃣1️⃣ Extract Numbers From a String

Description:

Extracts only numeric values from text that contains both letters and numbers.

Implementation Details:

Uses Matches activity

Iterates through extracted results

Stores numbers for output

Output:
Extracted number (e.g., from Order#12345 → 12345).

1️⃣2️⃣ Reverse Text

Description:

Reverses the characters in a given string.

Implementation Details:

Loops through characters

Builds reversed sequence

Displays final reversed text

Output:
Reversed string.

1️⃣3️⃣ Remove Special Characters

Description:

Cleans text by removing all non-alphanumeric characters.

Implementation Details:

Uses Matches to collect valid characters

Joins them back into a clean string

Output:
String containing only letters and numbers.

🛠️ Technologies Used
UiPath Studio

UiPath.System.Activities

File & Folder Activities

String Manipulation Activities

▶️ How to Run

Open the project in UiPath Studio

Run individual .xaml files based on the process

Observe outputs via:

Message Box

Output Panel

📊 Key Concepts Covered

File system automation

Date-based dynamic folder creation

File filtering and directory scanning

String splitting and joining

Extract-transform-clean text operations

Conditional logic for text processing

Workflow modularization

⚠️ Notes

Ensure folder paths exist before running workflows

Verify activity package dependencies

Use clear naming conventions for variables

Check loop and condition logic carefully

👩‍💻 Author

Sarah Carlyn Jeba.S
