## Overview
A Java console application that manages and displays student academic records for a class of 12 students across 6 subjects, calculating totals, averages, and assigning letter grades based on performance.

## File Information
- **Filename**: `student_scoresheet.java`
- **Language**: Java
- **Class Name**: `student_scoresheet`
- **Type**: Console Application

## Purpose
This program serves as a digital scoresheet system for educators to:
- Record student information and grades
- Calculate individual and class-wide statistics
- Assign performance rankings
- Generate a formatted academic report

## Features

### 1. **School Information Input**
Collects basic administrative details:
- School Name
- Teacher Name
- Grade Level
- Academic Year

### 2. **Student Data Collection**
For exactly **12 students**, the program captures:
- Student Name
- Scores in 6 subjects:
  - English
  - Math
  - History
  - Geography
  - Science
  - Programming

### 3. **Automated Calculations**

#### Individual Student Metrics:
- **Total Score**: Sum of all 6 subject scores (max: 600 points)
- **Letter Rank**: Performance-based grading:
  - **A**: ≥ 540 points (90%+)
  - **B**: 480-539 points (80-89%)
  - **C**: 420-479 points (70-79%)
  - **D**: 360-419 points (60-69%)
  - **F**: < 360 points (below 60%)

#### Class-Wide Statistics:
- **Subject Totals**: Cumulative scores for each of the 6 subjects
- **Subject Averages**: Mean score per subject across all students
- **Class Total**: Sum of all student scores
- **Class Average**: Overall mean score across all students and subjects

#### Rank Distribution:
- Count of students achieving each letter grade (A, B, C, D, F)

### 4. **Formatted Report Output**
Generates a professional tabular report displaying:
- Header with school information
- Column headers for all subjects
- Individual student records with scores, totals, and ranks
- Footer rows showing subject totals and averages
- Rank distribution summary

## Data Structures

### Arrays Used:
| Array Name        | Type     | Size | Purpose                         |
| ----------------- | -------- | ---- | ------------------------------- |
| `StudentNames`    | String[] | 12   | Store student names             |
| `English`         | float[]  | 12   | English subject scores          |
| `Math`            | float[]  | 12   | Math subject scores             |
| `Science`         | float[]  | 12   | Science subject scores          |
| `History`         | float[]  | 12   | History subject scores          |
| `Geography`       | float[]  | 12   | Geography subject scores        |
| `Programming`     | float[]  | 12   | Programming subject scores      |
| `studentTotal`    | float[]  | 12   | Individual student total scores |
| `studentRank`     | String[] | 12   | Letter grades for each student  |
| `subjectTotals`   | float[]  | 6    | Sum of scores per subject       |
| `subjectAverages` | float[]  | 6    | Average scores per subject      |

### Variables:
- `countA`, `countB`, `countC`, `countD`, `countF`: Rank distribution counters
- `classTotal`: Sum of all scores
- `classAverage`: Overall class average
- `scanner`: Scanner object for user input

## Program Flow

```
1. Initialize rank counters
2. Input school details (name, teacher, grade, year)
3. Loop 12 times to input student data:
   - Name and 6 subject scores
4. Process all student records:
   - Calculate individual totals
   - Assign letter ranks
   - Count rank distribution
   - Accumulate subject totals
5. Calculate class-wide statistics:
   - Class total
   - Subject and class averages
6. Display formatted report with all data
```

## Input Requirements

### School Details:
- School Name: String (text input)
- Teacher Name: String (text input)
- Grade: Integer
- Year: Integer

### Per Student (×12):
- Name: String (text input)
- Each Subject Score: Float (decimal numbers, typically 0-100)

## Output Format

The program generates a formatted table with:
- **Header Section**: School information
- **Data Section**: Tabular display with columns for:
  - Student Name (20 chars wide)
  - English, Math, History, Geography, Science, Programming scores
  - Total score
  - Letter Rank
- **Footer Section**: 
  - Row 1: Subject totals and class total
  - Row 2: Subject averages and class average
  - Rank summary line

## Grading System

| Letter Grade | Score Range | Percentage |
| ------------ | ----------- | ---------- |
| A            | 540-600     | 90-100%    |
| B            | 480-539     | 80-89%     |
| C            | 420-479     | 70-79%     |
| D            | 360-419     | 60-69%     |
| F            | 0-359       | 0-59%      |

## Technical Notes

### Input Buffer Management:
- Uses `scanner.nextLine()` to clear the input buffer after reading integers to prevent input skipping issues

### Formatting:
- Uses `printf` for aligned column output
- Employs formatting specifiers for consistent decimal places (`.2f` for 2 decimal points)
- Left-aligned text (`%-Ns`) and right-aligned numbers

## Dependencies
- `java.util.Scanner`: For console input handling