# Ex.05 Book Front Cover Page Design
# Date:5/12/2025
# AIM:
To design a book front cover page using HTML and CSS.

# DESIGN STEPS:
## Step 1:
Create a Django Admin project.

## Step 2:
Create an app in the Django interface.

## Step 3:
Create a folder named 'static' in the app folder.

## Step 4:
Create a new HTML file in the static folder.

## Step 5:
Write the HTML code with relevant CSS properties.

## Step 6:
Choose the appropriate style and color scheme.

## Step 7:
Insert the images in their appropriate places.

## Step 8:
Publish the website in the LocalHost.

# PROGRAM:
```
<html>
    <head>
    <meta charset="UFT-8">
    <meta name="viewport" content="width=device-width,initial-scale=1">
        <title>
            YOU HAVE REACHED SAM
        </title>

        <style>
                   body {
                    margin: 0;
                    padding: 0;
                    display: flex;
                    justify-content: center;   /* centers the whole div */
                    align-items: center;
                    height: 100vh;
                    background: #fff;
                }
            #book {
                 position: absolute;
                 width: 500px;                 /* div width */
                 height: 700px;                /* div height */
                 background-image: url(c:\\Users\\acer\\Downloads\\download.png);
                 background-size: cover;       /* fit image */
                 background-position: center;/* center image */
                 background-repeat: no-repeat; /* do not repeat */
                 border: 2px solid black;      /* optional */
        }

           #book h1 {
            position: relative;
            top: 20px;                  /* keep some space at top */
            text-align: center;         /* centers text horizontally */
            color: antiquewhite;

           }

           #book h5 {
  
            position: absolute;
  
            right: 40px;
  
            bottom: 10px;
  
            color: antiquewhite;

           }

        #book img {
            position: absolute;
            right: 10px;
            bottom: 60px;
            overflow: hidden;
            border-radius: 20%;
        }
        #book hr {
            align-self: center;

        }
        #book1 hr {
            position: absolute;
            right: auto;
            bottom: 350px;
        }
        </style>
    </head>

    <body>
        <div id="book">
            <h1>YOU HAVE REACHED SAM</h1>
            <img src="c:\Users\acer\Downloads\images (2).jpg" height="270px" width="200px">
            <h5>by DUSTIN THAO</h5>
            <hr width="200px" height="50px">
        <div id="book1">
            <hr width="500px" height="50px">
        </div>
                
            
        

    </body>

</html>
```
# OUTPUT:
<img width="1920" height="1080" alt="Screenshot 2025-12-11 094928" src="https://github.com/user-attachments/assets/aa9c6a30-1bc4-4427-828d-9fe8882bcb46" />

# RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
