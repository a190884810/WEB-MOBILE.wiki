The lab team has three members:

* Xie, Tian Cheng  class ID:33
* Acsenvil, Alex    class ID:1
* Burton, Matthew E class ID:5

# Snake Game & Google Search API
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
Based on what we have learnt in the second three weeks in the class. Our team was getting start on Angular development and the use of RESTful APIs.
<br><br>

## Objectives
The main aim of Lab2 will be get familiar with angular development. Testing the functionality of <br>
&ensp;&ensp; * Angular Components & Routers <br> 
&ensp;&ensp; * RESTful APIs <br>
&ensp;&ensp; * APIs call from external interface <br>
<br><br><br>

## Approaches/Methods 
### Snip of codes for the first task
<br>

### The HTML layout of the snake
* Data binding scores and best scores
* Setting bg colour style of the UI interface
* ngFor for padding the grid
* button using event binding to connect the ts file
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_2.png?raw=true)

### The module Import in module.ts
* Import the router
* Import the BestScoreManager
<br>

![](https://github.com/a19088er4810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_3.png?raw=true)

### Local storage for the score storage to use in the managebestscore class
* Using the interceptor to store and retrieve the data
* Parsing them into JSON type to stores in the local storage

<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_4.png?raw=true)

### Define the constant.ts layout
* For keyboard controller, colour setting and game mode setting
* Note for the up, down, right, left will be converted into 37-40
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_5.png?raw=true)

### Main snake.ts file
* Binding function definitions
* Variable definitions
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_6.png?raw=true)

* Handling colour setting, keyboard event and position update
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_7.png?raw=true)

* Timing count
* Obstacle setting
* Collision conditions judgement
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_8.png?raw=true)

* Collision handling continued
* Getting fruit score
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_9.png?raw=true)

* Gameover condition
* Random fruit setting
* Layout board setting
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_10.png?raw=true)

<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_11.png?raw=true)

## Google search API calling Task

### Basic framework of the html file
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/imageso itera/Snip20190308_12.png?raw=true)

* data binding from the api method in the ts file
* item.des;item.name; note: using for loop iteration to iterate getting the data
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_13.png?raw=true)

### The ts.file
* Getting the api key for accessing the backend api tool
* Retrieve the data as a map, converting the into the string from JSON type
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_15.png?raw=true)

<br><br>

## Deployment
### Snake Game Task
* The snake game UI interface
* Consist of the score documenting and the padding space for the game
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_17.png?raw=true)

* When the snake was running and getting fruit to gain score
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_19.png?raw=true)

* Mode selection at the beginning of the game and when the game over
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_18.png?raw=true)

### Google Search API Task

* Keyword search bar and the panel for displaying the information from the api data

![](https://github.com/a190884810/WEB-MOBILE/blob/master/Lab2_test/images/Snip20190308_20.png?raw=true)

## Evaluation & Contribution
* The snake game exhaust all members in the team. We all feel like noobs
* The game controller would be buggy somewhat to some extent.
* No time for better UI design
* Everyone is doing well in the project.

### Contribution
* Tian is mainly working on the second task and give support to the task 1
* Alex and Matt are mainly working on the task 1 and did a good job
<br><br><br>

## Related work
* Github link: https://github.com/a190884810/WEB-MOBILE/tree/master/Lab2_test
* Youtube： https://youtu.be/m62iwlYs8A0