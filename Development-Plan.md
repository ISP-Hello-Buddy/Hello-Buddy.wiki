The application will be implemented in 8 iterations. Each iteration has a duration of 1 week.

## Timeline

<!DOCTYPE html>

Iteration | Features
-- | --
1 | Write a proposal of the project. 
  | Create wiki pages on the github repository and make a plan.
2 | Initialize Hello Buddy webpage and Create a navbar(tabbar) of the webpage.
  | The tab bar contains a category, about us, creating an event, login and logout menu.
3 | Enable user authentication.
  | Users can login, logout and register.
  | Users can login via Facebook or Google also.
  | Display login, logout and register on the webpage.
  | Login menu on the tab bar can link to the login page and register also.
4 | Enable users to create their own events.
  | Users can add details such as date, time, place,  picture and type of the event on their own events.
  | Link the create events menu to the create event page.
5 | Create a category of the events and let users choose their own type of category in their events.
  | Display all events shown on the first page.
  | Create the join and leave button.
  | When the event is over, it will disappear on the webpage.
6 | Improve the UI of the webpage.
  | Let the users limit a person to join the events if the event is full the web page will pop up a message  “This event is full”.
  | Create delete button to let the owner of the events can delete the event in case anyone does not join yet.
7 | Allow everyone to view events.
  | Only logged in users can check who joined the events.
  | Create edit profile functions and display history of events that you joined on profile.
8 | Create a keycard condition.
  | Keycard is what the user uses to book an activity, conditionally, by On that day, users will get 1 card and disappear if not used on that day to prevent users from booking multiple events and not going, there will be penalties for those users.


## Milestones

teration | Milestone
-- | --
1 | Application displays a list of active polls and allows voting on each poll.
  | Application shows total "votes" for each choice in a poll. Results are persistent across restart.
2 | Ending date of a poll is enforced.
  | User can easily return to polls list from any page. Does not need to use browser "Back" button.
  | If a URL of unpublished poll is entered, user is redirected to polls list page.
3 | Users can login and logout.
  | Logged-in users can vote, but allowed only 1 vote per poll. User can change his/her vote on a poll.

## Software Process

* Iterative and Incremental Development with 1 week iterations
* Iteration plan with goal, milestones, and tasks updated before start of each iteration
* Project board and Issue Tracker are kept up-to-date and show actual status
* Github Flow to manage development using branches
* Unit testing and code review of all code
* Retrospective at the end of each week. A summary of findings is added to each Iteration Plan.

## Technology and Tools

* Python - programming language for server-side web application.
* Django web framework used for the application.
* Python extensions as needed, such as `python-decouple` to externalize configuration.
* Github as source code repository, issue tracking, and automatic testing.
* Github Wiki for project documents.
* Github Project for backlog, tasks, and work management.
* Pydev IDE (Eclipse) for coding.
* *Add your own technology & tools. You should update this during the project if you add/change your tools*.

## Open Issues

* How to respond to Pull Requests on an individual project?
* Do we have time to add deployment to a cloud service?