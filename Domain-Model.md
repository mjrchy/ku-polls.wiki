## UML Class Diagram
![](https://github.com/mjrchy/ku-polls/blob/iteration3/Domain%20Model%20UML.jpg)

## Explanation
|New Feature|New Logic|
|-----------|---------| 
|1. A visitor must authenticate (login) to submit only 1 vote or change their vote(s).|use django.contrib.authenUser for user authentication.|
|2. Users have the ability to change their vote on a poll during the voting period, and their new vote will replace their previous choice.|create new vote function which 1 user can vote 1 poll question and create Vote model to represent a vote by a voter for a choice on a poll question so the vote model will contain 2 attribute which are user and voted choice.|