This page will define the actions that people can take when they are trying to interact with the database for the scoring website.

Scoreboard page:
* Get user names and scores
* Send the user names and scores to the CDC virtual environment

Challenges page:
* Post flag to user's profile (this is how user's show they are done with a challenge)
* Get the list of challenges
* Get the status of each challenge for the current user
* Edit a challenge (admin only)
* Add a challenge (admin only)
* Remove a challenge (admin only)
* Reorder a challenge (admin only)
* Hide all challenges that have not been started or completed from all users (admin only)

Users page: (admin only)
* Promote user to admin
* Remove user from database
* Suspend user's account (only possible if the account was activate)
* Re-activate user's account (only possible if the account was suspended)

Login page:
* Sign up new user (admin only)
* Log in current user
* Logout current user

Example object being passed between server and client: (JSON object)
{
    {'action':'add'},
    {'name':'Test'},
    {'flag':'answer'},
    {'clue':'lorum ipsum'}
}