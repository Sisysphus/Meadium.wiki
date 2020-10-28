# Login
### _****_As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

## Questions
Will the user enter a username or an email address to login?
* User will login via email and password
What routes should we use for login?
* User will login via /login route
Where should the user be redirected after login?
* User will be redirected to the / homepage
Will we allow OAuth authentication via a third party?
* Not yet -- maybe in a future story
What happens if the user doesn't exist yet?
* Display the message Invalid Login :( please try again.
What happens if the user enters the wrong password?
* Display the message Invalid Login :( please try again.
Should this story include allowing a user to reset their password?
* Not yet -- maybe in a future story
Should logging in use session-based or use token-based authentication?
* We will use token-based auth for now