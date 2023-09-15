|New Feature|New Logic|
|-----------|---------| 
|1. A visitor must authenticate (login) to submit a vote or change their vote(s).
2. An authenticated user is allowed to cast only one vote per poll.|use django.contrib.authenUser for user authentication.|
|3. Users have the ability to change their vote on a poll during the voting period, and their new vote will replace their previous choice.||
|4. When a user revisits a poll they've already voted on, the list of choices displays their previous selection, often marked by a pre-selected radio button.

New Logic
1. The new feature for iteration3 is the user can vote only 1 vote for each poll question 
create Vote model to represent a vote by a voter for a choice on a poll question so the vote model will contain 2 attribute which are user and voted choice.
2. I need to change the domain model to fit this feature by use django.contrib.authenUser for user authentication.