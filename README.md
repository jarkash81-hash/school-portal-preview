# Adhwaa Al-Hedaya Schools - Weekly Planner System

A comprehensive weekly planner web application for managing school schedules, teacher allocations, and classwork/homework assignments.

## Features

### Admin Panel
- Upload teacher allocation Excel files
- Upload class schedule Excel files (multiple sheets for each class)
- View all registered teachers and their assignments
- Preview class schedules
- Export all data as JSON
- Clear all data

### Teacher Portal
- Login as a specific teacher
- Select from assigned classes via dropdown
- View weekly schedule with all periods (Sun-Thu, 7 periods)
- Enter Classwork (CW) and Homework (HW) for assigned subjects only
- Print schedules
- Auto-save functionality

## How to Use

### 1. Admin Login
- Select "Administrator" from the login dropdown
- Password: `admin123` (or leave empty for demo)

### 2. Upload Teacher Data
Create an Excel file (.xlsx) with the following columns:

| ID | Name | Email | Subjects | Classes |
|----|------|-------|----------|---------|
| T001 | Ahmed Hassan | ahmed@school.edu | Math, Physics | Grade4-ClassA, Grade5-ClassA |
| T002 | Sara Ali | sara@school.edu | English, Art | Grade4-ClassA, Grade4-ClassB |

**Note:** Subjects and Classes should be comma-separated.

### 3. Upload Schedule Data
Create an Excel file (.xlsx) with **multiple sheets**, one for each class.

**Sheet naming convention:** `Grade4-ClassA`, `Grade5-ClassB`, etc.

Each sheet should have this format:

| Day/Period | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|------------|---|---|---|---|---|---|---|
| Sunday | Math | English | Arabic | Science | PE | Art | Islamic Studies |
| Monday | Arabic | Math | English | Computer | Science | Math | PE |
| Tuesday | English | Science | Math | Arabic | Islamic Studies | Computer | Art |
| Wednesday | Math | Arabic | Science | English | Art | PE | Computer |
| Thursday | Arabic | English | Math | Science | Islamic Studies | Art | PE |

### 4. Teacher Login
- Select "Teacher" from the login dropdown
- Choose your name from the teacher list
- Select your class from the dropdown
- Click on cells with your subjects to enter CW/HW

## Grade Levels
- Grades 4 through 12

## Schedule Structure
- Days: Sunday to Thursday
- Periods: 7 per day

## Data Storage
All data is stored in the browser's localStorage and persists across sessions.

## Brand Colors
- Navy: #003366
- Green: #7ac143
- Red: #d01116
- Teal: #00A99D

## File Formats

### Teacher Allocation File (Required Columns)
1. **ID** - Unique teacher identifier
2. **Name** - Full teacher name
3. **Email** - Teacher email address
4. **Subjects** - Comma-separated list of subjects they teach
5. **Classes** - Comma-separated list of classes they can access

### Schedule File
- Excel workbook with multiple sheets
- Each sheet represents one class schedule
- Sheet name should match the class name (e.g., `Grade4-ClassA`)
- First row: Period headers (1, 2, 3, 4, 5, 6, 7)
- First column: Days (Sunday, Monday, Tuesday, Wednesday, Thursday)
- Cell content: Subject name

## Sample Teacher Data

```
ID,Name,Email,Subjects,Classes
T001,Ahmed Hassan,ahmed@school.edu,"Math, Physics","Grade4-ClassA, Grade5-ClassA"
T002,Sara Ali,sara@school.edu,"English, Art","Grade4-ClassA, Grade4-ClassB"
T003,Mohammed Omar,mohammed@school.edu,"Arabic, Islamic Studies","Grade4-ClassA, Grade7-ClassA"
T004,Fatima Khalid,fatima@school.edu,"Science, Biology","Grade6-ClassA, Grade7-ClassA"
T005,Yusuf Ibrahim,yusuf@school.edu,"Computer, Math","Grade9-ClassA, Grade10-ClassA"
```

## Technical Notes
- Built with vanilla JavaScript (no build tools required)
- Uses Tailwind CSS for styling
- Uses SheetJS (xlsx) library for Excel parsing
- Responsive design for desktop and mobile
- Print-friendly layout

## Getting Started
1. Open `index.html` in a web browser
2. Login as Admin (password: admin123)
3. Upload your Excel files
4. Share teacher login credentials with staff

---

Adhwaa Al-Hedaya Schools | Weekly Planner System
