# Ex03 Time Table
## Date:

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```python

<!DOCTYPE html>
<html>
<head>
    <title>Student Slot Time Table</title>

    <style>
        body {
            background-color: #EAF2F8;
            font-family: Georgia, serif;
            text-align: center;
            padding: 20px;
        }

        h1 {
            color: #172554;
            font-size: 30px;
        }

        h2 {
            color: #34495E;
            margin-top: 35px;
        }

        .student {
            color: #6C3483;
            font-size: 20px;
            font-weight: bold;
            line-height: 1.8;
        }

        table {
            width: 85%;
            margin: 20px auto;
            border: 5px solid #34495E;
            border-collapse: collapse;
            background-color: white;
        }

        th {
            background-color: #34495E;
            color: white;
            padding: 16px;
            font-size: 18px;
        }

        td {
            border: 2px solid #5D6D7E;
            padding: 15px;
            font-size: 17px;
        }

        .day {
            background-color: #D7BDE2;
            font-weight: bold;
        }

        .subject {
            background-color: #D5F5E3;
        }

        .lunch {
            background-color: #FAD7A0;
            font-weight: bold;
            writing-mode: vertical-rl;
            text-align: center;
            letter-spacing: 5px;
        }

        .free {
            background-color: #D6EAF8;
        }

        .details th {
            background-color: #6C3483;
        }

        .details td {
            background-color: #F5EEF8;
            text-align: left;
        }

        .details td:first-child {
            text-align: center;
        }

        tr:hover td {
            filter: brightness(0.95);
        }

    </style>
</head>

<body>

    <h1>STUDENT SLOT TIME TABLE</h1>

    <p class="student">
        STUDENT NAME: R. KEERTHIKA
        <br>
        REGISTER NUMBER: 26011835
    </p>

    <table>

        <tr>
            <th>DAY</th>
            <th>8-10</th>
            <th>10-12</th>
            <th>12-1</th>
            <th>1-3</th>
            <th>3-5</th>
        </tr>

        <tr>
            <td class="day">MONDAY</td>
            <td class="free">FREE SLOT</td>
            <td class="subject">WEB APP</td>
            <td class="lunch" rowspan="6">LUNCH</td>
            <td class="subject">PYTHON</td>
            <td class="free">FREE SLOT</td>
        </tr>

        <tr>
            <td class="day">TUESDAY</td>
            <td class="free">FREE SLOT</td>
            <td class="subject">STATISTICS</td>
            <td class="subject">ENGLISH</td>
            <td class="free">FREE SLOT</td>
        </tr>

        <tr>
            <td class="day">WEDNESDAY</td>
            <td class="free">FREE SLOT</td>
            <td class="free">FREE SLOT</td>
            <td class="subject">MENTOR</td>
            <td class="free">FREE SLOT</td>
        </tr>

        <tr>
            <td class="day">THURSDAY</td>
            <td class="subject">MACHINE</td>
            <td class="subject">STATISTICS</td>
            <td class="subject">ENGLISH</td>
            <td class="free">FREE SLOT</td>
        </tr>

        <tr>
            <td class="day">FRIDAY</td>
            <td class="subject">MACHINE</td>
            <td class="subject">PYTHON</td>
            <td class="subject">C PROGRAM</td>
            <td class="free">FREE SLOT</td>
        </tr>

        <tr>
            <td class="day">SATURDAY</td>
            <td class="subject">STATISTICS</td>
            <td class="subject">C PROGRAM</td>
            <td class="free">FREE SLOT</td>
            <td class="subject">WEB APP</td>
        </tr>

    </table>

    <h2>SUBJECT DETAILS</h2>

    <table class="details">

        <tr>
            <th>S.NO</th>
            <th>SUBJECT CODE</th>
            <th>SUBJECT NAME</th>
        </tr>

        <tr>
            <td>1.</td>
            <td>4S3-1</td>
            <td>PYTHON PROGRAMMING</td>
        </tr>

        <tr>
            <td>2.</td>
            <td>4V1-2</td>
            <td>COMMUNICATION ENGLISH</td>
        </tr>

        <tr>
            <td>3.</td>
            <td>4I3-1</td>
            <td>INTRODUCTION TO MACHINE LEARNING</td>
        </tr>

        <tr>
            <td>4.</td>
            <td>4W2-1</td>
            <td>WEB APPLICATION</td>
        </tr>

        <tr>
            <td>5.</td>
            <td>4C1-1</td>
            <td>C PROGRAMMING</td>
        </tr>

        <tr>
            <td>6.</td>
            <td>4S2-1</td>
            <td>STATISTICS</td>
        </tr>

    </table>

</body>
</html>
```

## OUTPUT
<img width="1852" height="886" alt="Screenshot 2026-12-13 200127" src="https://github.com/user-attachments/assets/662e91a4-5870-48e1-8013-3f13a83dd493" />
<img width="1837" height="567" alt="Screenshot 2026-12-13 200143" src="https://github.com/user-attachments/assets/791d8492-b14e-4841-99fb-f2c255ace429" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
