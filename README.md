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
<html>
    <head>
        <title>SLOT TIME TABLE</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <center>
                <h1>SLOT TIME TABLE-JAGADEEP K(26015584)</h1>
        </center>
        <table class="table" table-dark>
            <tr class="danger">
                <th>DAY/TIME</th>
                <th>MONDAY</th>
                <th>TUESDAY</th>
                <th>WEDNESDAY</th>
                <th>THURSDAY</th>
                <th>FRIDAY</th>
                <th>SATURDAY</th>
            </tr>
            <tr class="warning">
                <th>8.00-9.30</th>
                <td>Free</td>
                <td>MATH-AI </td>
                <td>MATH-AI</td>
                <td>Free</td>
                <td>MATH-AI</td>
                <td>Free</td>
            </tr>
            <tr class="success">
                <th>9.30-9.45</th>
                <td>Break</td>
                <td>Break</td>
                <td>Break</td>
                <td>Break</td>
                <td>Break</td>
                <td>Free</td>
            </tr>
            <tr class="danger">
                  <th>9.45-11.15</th>
                  <td>EDM</td>  
                  <td>FWAD</td>
                  <td>Free</td>
                  <td>EDM</td>
                  <td>FWAD</td>
                  <td>Free</td>
            </tr>
            <tr class="warning"> 
                  <th>11.15-12.15</th>
                  <td>Lunch Break</td>
                  <td>Lunch Break</td>
                  <td>Lunch Break</td>
                  <td>Lunch Break</td>
                  <td>Lunch Break</td>
                  <td>Free</td>

            </tr>
            <tr class="success">
                <th>12.15-1.15</th>
                <td>Mentor Meet</td>
                <td>Mentor Meet</td>
                <td>Mentor Meet</td>
                <td>Mentor Meet</td>
                <td>Mentor Meet</td>
                <td>Free</td>
             </tr>
             <tr class="danger">
                <th>1.15-2.45</th>
                <td>FWAD</td>
                <td>Free</td>
                <td>Free</td>
                <td>CE</td>
                <td>Free</td>
                <td>Free</td>
             </tr>
             <tr class="warning">
                <th>2.45-3.00</th>
                <td>Break</td>
                <td>Break</td>
                <td>Break</td>
                <td>Break</td>
                <td>Break</td>
                <td>Free</td>
             </tr>
             <tr class="success">
                <th>3.00-4.30</th>
                <td>DE</td>
                <td>CE</td>
                <td>CA</td>
                <td>DE</td>
                <td>CA</td>
                <td>Free</td>
             </tr>
        </table>
        <br>
        <table class="TABLE">
            <tr class="info">
                <th>S.NO.</th>
                <th>SUBJECT CODE</th>
                <th>SUBJECT NAME</th>
            </tr>
            <tr class="danger">
                <td>1.</td>
                <td>19AI414</td>
                <td>Fundamental of Web Application Development(FWAD)</td>
            </tr>
            <tr class="warning">
                  <td>2.</td>
                  <td>19AI220</td>
                  <td>Mathematics for Artificial intelligence(MATH-AI)</td> 
            </tr>
            <tr class="success">
                 <td>3.</td>
                 <td>19EE404</td>
                 <td>Digital Electronic(DE)</td>

            </tr>
            <tr class="danger">
                  <td>4.</td>
                  <td>26ODJ131</td>
                  <td>Communicative English(CE)</td> 
            </tr>
            <tr class="warning">
                 <td>5.</td>
                 <td>19CS305</td>
                 <td>Computer Architecture(CA)</td>  
            </tr>
            <tr class="success">
                 <td>6.</td>
                 <td>19AI414</td>
                 <td>Engineering Design and Modelling(EDM)</td>  
            </tr>
        </table>
    </body>
</html>
```
## OUTPUT:

![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
