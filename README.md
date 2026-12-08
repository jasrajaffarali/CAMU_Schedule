# Ex08 CAMU Schedule using Bootstrap
## Date:07/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
timetable.html
<html>
    <head>
        <title>SLOT TIME TABLE</title>
    </head>
     <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
        <table class="table">
    <body bgcolor="White">
        <h1><center><b>TIME TABLE</b></center></h1>
        <h2><center>JASRA J - 26017472</center></h2>
        <table class="table">
            <center>
                <tr class="bg-primary">
                    <th>Day/Time</th>
                    <th>Monday</th>
                    <th>Tuesday</th>
                    <th>Wednesday</th>
                    <th>Thursday</th>
                    <th>Friday</th>
                    <th>Saturday</th>
                </tr>
                <tr class="bg-warning">
                    <td>8.00-9.30</td>
                    <td>Free Slot</td>
                    <td>CLC</td>
                    <td>DE</td>
                    <td>CA</td>
                    <td>PYTHON</td>
                    <td>DE</td>
                </tr>
                <tr class="bg-info">
                    <td>9.45-11.15</td>
                    <td>PYTHON</td>
                    <td>CA</td>
                    <td>FREE SLOT</td>
                    <td>CLC</td>
                    <td>FREE SLOT</td>
                    <td>FWAD</td>
                </tr>
                <tr class="bg-success">
                    <td>11.30-12.15</td>
                    <td>MENTOR MEET</td>
                    <td>LUNCH</td>
                    <td>LUNCH</td>
                    <td>LUNCH</td>
                    <td>LUNCH</td>
                    <td>LUNCH</td>
                </tr>
                <tr class="bg-warning">
                    <td>12.15-12.59</td>
                    <td>LUNCH</td>
                    <td>MENTOR MEET</td>
                    <td>MENTOR MEET</td>
                    <td>MENTOR MEET</td>
                    <td>MENTOR MEET</td>
                    <td>LUNCH</td>
                </tr>
                <tr class="bg-info">
                    <td>1.15-2.44</td>
                    <td>FREE SLOT</td>
                    <td>CMA</td>
                    <td>FREE SLOT</td>
                    <td>CDS</td>
                    <td>FWAD</td>
                    <td>FWAD</td>
                </tr>
                <tr class="bg-success">
                    <td>3.00-4.30</td>
                    <td>CMA</td>
                    <td>PYTHON</td>
                    <td>EMPD</td>
                    <td>EMPD</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                </tr><br></br>
        </center>
    </body>
</html>

```

## OUTPUT:
![alt text](<Screenshot (46).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
