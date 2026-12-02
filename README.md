# Ex04 Time Table
## Date:2/12/2026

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
    <title>Timetable</title>
</head>
<body>
    <center>
        <img src="slot/logo.png" width="500px">
    </center>
    <h3 align="center">SLOT TIME TABLE - STUDENT NAME ( ROLL NO.26018353 )</h3>
    <table align="center" border="5" cellpadding="6" cellspacing="2" bgcolor="cyan">
        <tr>
            <th bgcolor="yellow">Day</th>
            <th bgcolor="yellow">8-10</th>
            <th bgcolor="yellow">10-12</th>
            <th bgcolor="yellow">12-1</th>
            <th bgcolor="yellow">1-3</th>
            <th bgcolor="yellow">3-5</th>
        </tr>
        <tr>
            <th bgcolor="yellow">MONDAY</th>
            <td>PYTHON PROGRAMMING</td>
            <td>CALCUS  AND MATRIX ALGEBRA</td>
            <td>MENTOR MEETING</td>
            <td>WEB APPLICATION</td>
            <td>COMPUTER ARCHIECTURE</td>
        </tr>
        <tr>
            <th bgcolor="yellow">TUESDAY</th>
            <td>COMMUNICATIVE ENGLISH</td>
            <td>COMMUNICATIVE ENGLISH</td>
            <td>FREE SLOT</td>
            <td>CALCUS  AND MATRIX ALGEBRA</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
        </tr>
        <tr>
            <th bgcolor="yellow">WEDNESDAY</th>
            <td>DIGITAL ELECTRONICS</td>
            <td>FREE SLOT</td>
            <td>MENTOR MEETING</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <th bgcolor="yellow">THURSDAY</th>
            <td>PYTHON PROGRAMMING</td>
            <td>WEB APPLICATION</td>
            <td>MENTOR MEETING</td>
            <td>FREE SLOT</td>
            <td>COMPUTER ARCHIECTURE</td>
        </tr>
        <tr>
            <th bgcolor="yellow">FRIDAY</th>
             <td>PYTHON PROGRAMMING</td>
            <td>FREE SLOT </td>
            <td>MENTOR MEETING</td>
            <td>FREE SLOT</td>
            <td>COMPUTER ARCHIECTURE</td>
        </tr>
        <tr>
            <th bgcolor="yellow">SATURDAY</th>
            <td>DIGITAL ELECTRONICS</td>
            <td>ENGINEERING DESIGN AND MODELLING</td>
            <td>MENTOR MEETING</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>
    </table>
    <br>
    <table border="5" cellpadding="7" cellspacing="2" align="center">
        <tr>
            <th>S.NO</th>
            <th>SUBJECT CODE</th>
            <th>SUBJECT NAME</th>
        </tr>
        <tr><th>1.</th><td>19AI301</td><td>PYTHON PROGRAMMING</td></tr>
        <tr><th>2.</th><td>19EN101</td><td>COMMUNICATION ENGLISH</td></tr>
        <tr><th>3.</th><td>19EE404</td><td>DIGITAL ELECTRONICS</td></tr>
        <tr><th>4.</th><td>19CS305</td><td>COMPUTER ARCHIECTURE</td></tr>
        <tr><th>5.</th><td>19MA201 </td><td>CALCUS  AND MATRIX ALGEBRA</td></tr>
        <tr><th>6.</th><td>19AI414</td><td> WEB APPLICATION </td></tr>
        <tr><th>7.</th><td>19AI302 </td><td>ENGINEERING DESIGN AND MODELLING</td></tr>


    </table>

</body>
</html>
```

## OUTPUT
<img width="1600" height="781" alt="image" src="https://github.com/user-attachments/assets/937454a5-aef8-4a7a-8544-ac1f1276cf0d" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
