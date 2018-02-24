The purpose of this project is to introduce Augmented reality in Advertising which would help the companies to market their product.
We chose Furniture Design as our field of Advertising
## Existing Work:
•	TheMine: Furniture placement app
•	IKEA place: Furniture placement app
•	Amazon Shopping: Furniture placement (iOS), product recognition using camera/barcode, and product search
Initially we have started with the front end development of our web application.
Did some coding using html,css and js to give a overview of how and what our app will do.
 
Added a video as well to get a better understanding of our project features.


 

 

We have used two existing services for our project:
One of them is the code to scan markers
https://cdn.rawgit.com/jeromeetienne/AR.js/1.5.0/aframe/examples/vendor/aframe/build/aframe.min.js

Other is used to use the AR-Camera in our application
https://cdn.rawgit.com/jeromeetienne/AR.js/1.5.0/aframe/build/aframe-ar.js
## The proposed architecture diagram is as follows:
 

## Testing:


1. Unit Test Cases
ID	Test Cases	Input Value	Expected Output
1.1	On the open of application		.The front camera should be enabled
2.1	Scan the ‘hiro’ marker (maybe a hardcopy)
		Scan successfully
2.2	Display a sphere on the marker		Display successfully

2. Unit Test Results	
ID	Test Cases	Pass/Fail	Date Tested
1.1	On the open of application	Pass	2/23/2018
2.1	Scan the ‘hiro’ marker (maybe a hardcopy)
	Pass	2/23/2018
2.2	Display a sphere on the marker	Pass	2/23/2018

## Implementation:
We have implemented the application using AR.js on web in this increment.
Some of the code snippets are as follows:
 
 ARToolKit is an open-source library that we use to localize it through the phone camera.
## Deployment:
We can experience efficient augmented reality for the web directly on your phone without installing any applications. We can host it on a server so that it can be accessible on phone.
Here are the screenshots of the working application:
The first image shows the activation of the web camera once the application is opened.
 
This image shows the marker which we have used to scan.
 
The next image displays the sphere on the scan of the marker.
 


## Work completed:
We have began writing the code for the project. We were able to run the application on web successfully. As of now, the application is able to scan the ‘hiro’ marker and successfully display the sphere on top of it.
 

## Work to be completed: 
We have to still work on the display of furniture instead of sphere. 
Design of an intelligent audio recognition model will help the specially abled people who are not able to hear properly
The model will also have the features for advertisement of Online products.

 

## Issues:

We’re still figuring out to host the same application on the server and to display the furniture images instead of the sphere in this case.
We hope to complete the same by next increment.
## Bibliography:
https://www.economist.com/blogs/schumpeter/2012/09/augmented-reality-advertisinghttps://www.slideshare.net/yashkaushik2/augmented-reality-application-final-year-project-62515214 https://www.forbes.com/sites/forbesagencycouncil/2017/06/13/11-creative-uses-of-augmented-reality-in-marketing-and-advertising/#20e4183d6b12 https://qz.com/1089554/virtual-reality-and-augmented-reality-are-the-future-of-digital-advertising/
