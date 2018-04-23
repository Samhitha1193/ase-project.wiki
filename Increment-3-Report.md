# Existing Services/REST API:

There are similar apps like TheMine, IKEA and Amazon shopping which are the used for the advertising of the furniture. Ours is a similar application which scans the marker and displays the furniture on it.
We are also planning to use the speech to text recognition in our project which would help the disabled people as well.

# Design:
The following is the proposed Architecture diagram for our project.
![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/workflow.png)

Sequence diagram for our project:

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/sequence.png)


# Testing:

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/Screen%20Shot%202018-03-19%20at%2010.06.48%20PM.png)

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/Screen%20Shot%202018-03-19%20at%2010.07.01%20PM.png)

# Implementation:
We have implemented the project using ThingWorx Studio. ThingWorx studio is a latest tool for Augmented Reality which helps the developers to develop AR applications with ease. It helps us to build AR apps irrespective of the platform which provides advantage to the companies to advertise their product. We don’t need to write lengthy lines of code for the implementation using this tool.

The major advantages of using this tool are:
* Cost reduction
* Easy to use
* Platform independent
* Supports the access on multiple devices.
* Also enables to build animations.
* It can be used for IoT data as well.


### Procedure:

Create Account on ThingWorx Studio.

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/3_account%20configuration.JPG)

Give the default URL in the next page.

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/4_default%20url.JPG)


Install ThingWorx Studio on laptop.

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/install.JPG)

Now we're ready to use the tool. We need to configure the tool.

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/thingworx%20running.JPG)

Create an AR project

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/5_creating%20project.JPG)
Connect to the server portal.

Add a thingmark.
![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/6_thingmarxmarker.JPG)

Configure the AR project.

Place the thingmark.
![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/13_marker.JPG)

Import and add 3D object. Here we have used the coffee table as example.
![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/10_3Dmodelling.JPG)

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/11_coffetableobject.JPG)

Add 2D widgets.Bind them to 3D widgets.This was 3D modelling. It was done using GrabCad libraries and tutorials.
![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/12_makingwidgets.JPG)

Save, Review and publish to test the application.
The following is the preview of the screenshot upon the scanning of the marker.

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/14_preview.JPG)

Code for publish.js:
Initialise the variables and the function to connect to the app.
![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/Screen%20Shot%202018-03-19%20at%209.23.51%20PM.png)

Code for publishing the application:
![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/Screen%20Shot%202018-03-19%20at%209.24.00%20PM.png)

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/Screen%20Shot%202018-03-19%20at%209.24.09%20PM.png)

Css styling code snippets:

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/Screen%20Shot%202018-03-19%20at%209.57.01%20PM.png)

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/Screen%20Shot%202018-03-19%20at%209.57.15%20PM.png)

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/Screen%20Shot%202018-03-19%20at%209.57.28%20PM.png)
# Deployment:

We have deployed the application on the phone and were able to display the coffee table in 3D upon scanning of the marker in Augmented Reality.
Below are the images taken while implementing the application on phone.
The initial screen is for the login.
![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/IMG-4051.JPG)

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/IMG-4052.JPG)

The following is the first screen after successful login.

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/IMG-4053.JPG)

This screen shows to scan the code so that the image can be displayed in 3D.

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/IMG-4050.JPG)

Scanning of the image:

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/mobile%20scan.jpeg)

Once the image is scanned, the coffee table is displayed in Augmented Reality.

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/coffe%20table%20sample.jpeg)

Upon adjusting the image position using the symbols on the top, it looks like this:

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/ar%20coffee%20table.jpeg)
# Project Management:
## Work completed:
   In phase-1 of the project, we have completed the work till displaying the shape of sphere upon scanning of the marker. Since the work was difficult with android native app and to test, we have done the app which is platform independent. It works both on ios and Android.
Tasks and responsibility:
Samhitha - Code to display object, report (25%) - 30 hours approximately
Swati Singh - 3D modelling, front end (25%) - 30 hours approximately
Zeenat - Speech to text (25%) - 30 hours approximately
Khushal - Speech to text (25%) - 30 hours approximately

![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/increment%202.png)

## Work to be completed:
80% of the project is already completed. We would be mostly working on the display of more furniture objects in Augmented Reality and to improvise the front end. 

Tasks and responsibility:
Swati Singh - Code to display object, report - 30 hours approximately
Samhitha Tummanapalli - 3D modelling, front end - 30 hours approximately
Zeenat - Speech to text - 30 hours approximately
Khushal - Speech to text  - 30 hours approximately


![](https://github.com/Samhitha1193/ase-project/blob/master/increment%202/documentation/increment%203.png)
## Issues:
One of the major issue which we faced was that the speech to text recognition was easier on android and hence they were working on it. Hence now we have decided upon the development of web app which can be deployed both on android and ios.

# Bibliography:
https://www.ptc.com/en/products/augmented-reality/thingworx-studio
https://www.youtube.com/watch?v=O0vOJRwSZUU
https://developer.thingworx.com/