# Automated File Organizer & Cleanup Utility

## Task 3 – Python Programming Internship

### Project Description
The Automated File Organizer is a Python-based desktop automation utility that automatically organizes files into different folders according to their file extensions.

It reduces manual effort and keeps directories such as Downloads clean and organized.

### Features
- Automatically identifies file extensions.
- Creates category folders dynamically.
- Moves files into appropriate folders.
- Handles duplicate filenames.
- Handles permission errors and file exceptions.
- Generates execution logs.
- Displays an execution summary.

### Technologies Used
- Python 3
- OS Module
- Shutil Module
- Pathlib Module
- Logging Module

### Folder Structure

```text
Task3_File_Organizer/
│
├── organizer.py
├── README.md
├── organizer.log
│
└── Downloads/
    ├── Documents/
    ├── Images/
    ├── Videos/
    ├── Archives/
    ├── Code/
    └── Others/
```

### File Categories

| Extension | Category |
|---|---|
| .pdf, .docx, .txt | Documents |
| .jpg, .png, .jpeg | Images |
| .mp4, .mkv, .avi | Videos |
| .zip, .rar, .7z | Archives |
| .py, .java, .cpp | Code |
| Other extensions | Others |

### Installation and Execution

**Step 1:** Install Python 3 on your computer.

**Step 2:** Open the project folder in VS Code.

**Step 3:** Open the terminal.

**Step 4:** Run the following command:

```bash
python organizer.py
```

**Step 5:** Enter the directory path you want to organize, or press Enter to use the default Downloads folder.

### Expected Output

```text
AUTOMATED FILE ORGANIZER

Moved: resume.pdf -> Documents
Moved: photo.jpg -> Images
Moved: video.mp4 -> Videos

========== EXECUTION SUMMARY ==========
Total files moved: 3
Total files skipped: 0
Total files failed: 0
=======================================
```

### Error Handling
The program handles:
- PermissionError
- FileExistsError
- OSError
- Duplicate filenames

### Logging
The program generates an `organizer.log` file to record file movement operations and errors.

### Conclusion
This project demonstrates Python file handling and desktop automation using OS libraries. It helps automate directory management, reduces manual work, and improves file organization.

### Developed By
**Name:** Khushal

**Internship:** Python Programming Internship

**Task:** Task 3 – Automated File Organizer & Cleanup Utility
