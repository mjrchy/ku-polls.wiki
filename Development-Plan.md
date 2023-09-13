The application will be implemented in 3 iterations. Each iteration has a duration of 1 week.

## Timeline

| Iterations                               | Features        |
|:--------------------------------------|--------------------|
|  1             | Admin can add and edit the polls question and choices in each question.   |
|                | Users can view all polls questions and choose any published questions to vote.   |
|                | Users can select the choices by radio buttons and click vote to submit the voting choice. |
|                | After voting the polls, the application will show the results of that polls question. |
|                | Users can vote many questions.|
|                | Users can't vote the question which publish in the future or isn't publish yet.|
|  2             |   Users can view all poll questions which current date and time between published date and end date.
|               | Users can view the result and click back to main page.|    
|               | Users can access the main page by the actual url.|   
|               | Visitor can view results without voting.|   
|               | Questions can be added without published date and end date.|   
| 3             | Each authenticated visitor is granted one vote for each poll question.|
|               |A user has the ability to review their prior vote on a poll.|
|               |Users are allowed to modify their choice for a poll question and submit it again within the polling timeframe.|
|               |Visitors have the option to log in and log out.|
|               |To participate in a poll, visitors must be authenticated, but any visitor can browse the list of accessible polls and observe the current voting outcomes.|

## Milestones
| Iterations | Features |
|:--------------------------------------|--------------------|
| 1          | Application displays all published questions in the first page. |
|            | Application displays the questions and choices after the users select the polls. |
|            | Application displays the results of voting. |
| 2         |Visitor can view results without voting.
|           |Application can be accessed the main page by the actual url.|
|           |Questions can be added without published date and end date.|
|           |Users can vote only 1 poll questions.|
|           |Application displays only questions which current date and time between published date and end date.|
|           |Users can view the result and click back to main page.|
|           |Users can access the main page by the actual url.|
| 3         |Planning the iteration 3.|
|           |Create domain model.|
|           |Adding new features of iteration 3.|
|           |Write Unit tests.|
|          |Customize the new page of the application.|
|          |Completing iteration 3.|                             

## Technology and Tools

1. Python Programming Language: Known for its simplicity and readability, Python is a versatile choice for web development.
2. Django Web Framework: Django provides a platform for web app development with built-in features for routing, databases, and user authentication.
3. GitHub: GitHub serves as a repository for source code, offering issue tracking and automated testing through GitHub Actions.
4. GitHub Wiki: GitHub Wiki is used for creating and maintaining project documentation.
5. GitHub Project: GitHub Projects facilitates task management, offering task boards for visualizing progress.
6. VSCode: is a preferred code editor due to its extensibility and features.
7. Python-decouple: externalize configuration data.