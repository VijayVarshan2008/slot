# Ex02 Time Table
## Date: 10/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM

```
<!DOCTYPE html>
<html>
<head>
    <title>My Slot Time Table</title>
</head>

<body>

<center>

    <img src="logo.png" height="120" width="650">

    <h2>SLOT TIME TABLE - M VIJAY VARSHAN (26010204)</h2>

    <table border="3" cellpadding="15" cellspacing="3"
           bgcolor="cyan" width="1100"
           style="font-size:18px;">

        <tr bgcolor="yellow">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr>
            <th bgcolor="yellow">8-9:30</th>
            <td>PYTHON PROGRAMMING</td>
            <td>PYTHON PROGRAMMING</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td>PUBLIC SPEAKING</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td>COMPUTER ARCHITECTURE</td>
        </tr>

        <tr>
            <th bgcolor="yellow">9:45-11:15</th>
            <td>ENGINEERING MECHANICS</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>COMPUTER ARCHITECTURE</td>
            <td>FREE SLOT</td>
            <td>CAREER DEVELOPMENT SKILLS</td>
        </tr>

        <tr>
            <th bgcolor="yellow">11:30-12:15</th>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>SCOT MENTOR MEET</td>
            <td>FREE SLOT</td>
            <td>SCOT MENTOR MEET</td>
            <td>SCOT MENTOR MEET</td>
        </tr>

        <tr>
            <th bgcolor="yellow">12:15-1</th>
            <td>SCOT MENTOR MEET</td>
            <td>SCOT MENTOR MEET</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>

        <tr bgcolor="yellow">
            <th>1-1:15</th>
            <td colspan="6"><center>LUNCH</center></td>
        </tr>

        <tr>
            <th bgcolor="yellow">1:15-2:45</th>
            <td>FREE SLOT</td>
            <td>ENGINEERING MECHANICS</td>
            <td>PYTHON PROGRAMMING</td>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
            <td>FREE SLOT</td>
            <td>PUBLIC SPEAKING</td>
        </tr>

        <tr>
            <th bgcolor="yellow">3-4:30</th>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td>FREE SLOT</td>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
            <td>FREE SLOT</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
        </tr>

    </table>

    <br><br>

    <table border="2" cellpadding="12" cellspacing="2"
           width="850" style="font-size:17px;">

        <tr>
            <th>S.No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>1.</td>
            <td>19AI301</td>
            <td>FUNDAMENTALS OF PYTHON PROGRAMMING</td>
        </tr>

        <tr>
            <td>2.</td>
            <td>19AI303</td>
            <td>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</td>
        </tr>

        <tr>
            <td>3.</td>
            <td>19AI414</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
        </tr>

        <tr>
            <td>4.</td>
            <td>19MA201</td>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
        </tr>

        <tr>
            <td>5.</td>
            <td>19EN105</td>
            <td>PUBLIC SPEAKING</td>
        </tr>

        <tr>
            <td>6.</td>
            <td>19CS305</td>
            <td>COMPUTER ARCHITECTURE</td>
        </tr>

        <tr>
            <td>7.</td>
            <td>19EY708</td>
            <td>CAREER DEVELOPMENT SKILLS</td>
        </tr>

        <tr>
            <td>8.</td>
            <td>19AI302</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
        </tr>

        <tr>
            <td>9.</td>
            <td>ECA-SCOFT-M</td>
            <td>SCOT MENTOR MEET</td>
        </tr>

    </table>

</center>

</body>
</html>
```

## OUTPUT
<img width="1732" height="1026" alt="image" src="https://github.com/user-attachments/assets/d920306f-b2a9-4848-b98f-7066f06b503d" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
