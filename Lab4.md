The lab team has three members:

* Xie, Tian Cheng  class ID:33
* Acsenvil, Alex    class ID:1
* Burton, Matthew E class ID:5


***

***
## Report Content
1. Introduction
1. Objectives
1. Approaches/Methods
1. Workflow
1. Deployment
1. Evaluation & Discussion
1. Related work
<br><br>

## Introduction 
In this lab report, we will give a view for how to create a simple but practical android application with those features
1.Service:Use at least twohardware features likeLocation or Sensors or Media or Camera etc...
2.API:Use any of the Machine Learning/ Social Media related API (Except the one used in ICP3)
3.Storage: Use either firebase or open SQLite or file storage
4.Layout:Use at least oneGrid Layout
5.UI/UX Design:The app should have a good UI/UX. 
<br><br>

## Objectives
In this lab, for the service function, I refer the code we have done in hardware to take the photo with the camera in my phone. I created a simple calendar and use a local storage database to store the added event. In other words, you can simply add or delete events you want inside the calendar. For the SQL database, I link it to a feature called budget, which you can store the cost of the item inside the database. Plus, I am using firebase authentication for login and logout service. For the API part, I am using the IBM Watson image recognition API which is a Deep Learning API supported by IBM company. I cannot load the credential information of the API service because of the charge. But I can post the snip of the code. <br>
&ensp;&ensp; * Firebase Authentication <br> 
&ensp;&ensp; * Local storage <br>
&ensp;&ensp; * SQ Lite <br>
&ensp;&ensp; * Camera and Image recognition API <br>
<br><br><br>

## Approaches/Methods 
### Snip of codes for the task
<br>

### The main activities of the app
* Main activities overview
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/1.png?raw=true)

### Show the calendar 

<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/2.png?raw=true)

### Insert the events you want to add to the calendar
* Setting the basic information of the event
* Parse them to the calendar

<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/3.png?raw=true)

### Take picture to verify the hardware service 

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/4.png?raw=true)

### Budget functionality
* Store the cost of the item into the SQL database
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/5.png?raw=true)

* Firebase authentication of the application
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/6.png?raw=true)

* API Setting, Prediction result show up
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/7.png?raw=true)


## Android Application deployment

### Login UI, Firebase user connection
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/8.jpeg?raw=true)

* Application UI
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/9.jpeg?raw=true)

### The calendar activity
* Events operation
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/10.jpeg?raw=true)

<br><br>

* Detail information of the event
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/10.2.jpeg?raw=true)

<br><br>

* Insert the data into the SQL database, for storing the cost of items information (budget functionality) 
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/11.jpeg?raw=true)

<br><br>

* Test the delete button
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/12.jpeg?raw=true)

<br><br>

* Camera hardware

<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/13.jpeg?raw=true)

* Store the photo
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/14.jpeg?raw=true)

* Image Recognition API
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/15.jpeg?raw=true)



## Evaluation & Contribution
* API set up took much time
* Wired issue when we were testing it on simulator


### Contribution
* Tian is mainly working on the android application

<br><br><br>

## Related work
* Github link: https://github.com/a190884810/WEB-MOBILE
* Youtube： https://youtu.be/SRpcvKWFihk