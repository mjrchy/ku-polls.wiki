## Goal
In KU Polls Iteration 3, the main goal is to enable authenticated visitors  to vote once per poll question, view their previous votes, and change/resubmit their choices during the polling period. Additionally, a user-friendly login/logout system will be implemented, with the requirement that visitors must be authenticated to vote while still allowing all visitors to access the list of available polls and voting results.

## Milestone
1. Planning the iteration 3.
2. Create domain model.
3. Adding new features of iteration 3.
4. Write Unit tests.
5. Customize the new page of the application.
6. Completing iteration 3.

## Features
1. A visitor must authenticate (login) to submit a vote or change their vote(s).
2. An authenticated user is allowed to cast only one vote per poll.
3. Users have the ability to change their vote on a poll during the voting period, and their new vote will replace their previous choice.
4. When a user revisits a poll they've already voted on, the list of choices displays their previous selection, often marked by a pre-selected radio button.
5. Upon submitting a vote, users receive a visual confirmation, typically in the form of a message on the following page.
6. Visitors have the option to log in and log out.
7. Links for "Login" or "Logout" are consistently displayed on most or all web pages, often following best practices in user interface design, such as placing them in a common header or sidebar.

## Acceptance Criteria
1. The application can run.
2. The application passes all unit tests.
3. Visitors must log in or create an account to vote, and users have the ability to log in and log out.
4. Authenticated visitors can vote once per poll question, review their past votes, and modify and resubmit their votes during the polling period.


