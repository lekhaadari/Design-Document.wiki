Welcome to the Design-Document wiki!
# My App Name
[1-2 sentence description of the app]

​UC Study Buddy

This app is meant for UCSB students who study at Davidson Library to meet and study with other students studying the same subjects at the same time.

## Audience
[Who cares/uses it? why?]

UCSB students use it to study collaboratively.​

## Experience
A user opens the app... [complete this thought]

and checks in at the library with the department and subject that they are studying as well as how long they will be studying. They can filter the feed to find other people whom they can study with at the moment. Finally, they can message these users and set up a study session.
​
# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]
​
We are dealing with students' : department, subject, check-in duration, location(?), friends
class: student
struct: color

## Views
[What custom views do we need to create? Include pictures of your prototypes/sketches!]

we are dealing with table views (feed), and UIViews (drop down menus)
​
## Controllers
[What controllers will we need? What will they do?]
​
we will need a table view controller for the feed (and filtered table views), a view controller with selection cells for students to select their department / subject / library duration, and a view controller for messaging

## Other
[Any other frameworks / things we will need? Helpers? Services?]

we will need firebase
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- task 1 : set up firebase / cocoa pods
- task 2 : do authentication / login
- task 3 : create student model
- task 4 : set up drop down selection menus (single view controller)
- task 5 : set up table view feed (single view controller)
- task 6 : set up filtered feeds (two single view controllers)
- task 7 : set up messaging (single view controller)
- task 8 : find and fix bugs
- task 9 : polish

​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- task 1 : login menu
- task 2 : drop down selection menus
- task 3 : feed
- task 4 : filtered feeds
- task 5 : messaging services
- task 6 : gps location(?)
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- task 1 : fix bugs
- task 2 : polish UI
- task 3 : ship
- [...]