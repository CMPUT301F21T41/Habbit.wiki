# Final Demo

- tells a story 
- involves the audience
	- ask the audience certain inputs in the app
# Bugs: 

1. If any of the location is null, the app crashes when we view the habit events of the associated habit.
2. After taking a photo, pressing cancel or the back button crashes the app.

# Preliminary step:

1. enable location access for the app


# Steps

* 1. Open the app

* 2a. Register an account  
* // 2b. Show how the password is not stored in plain text, hashing added. 

## Creating a habit 
* 3a. Ask audience possible habit names, otherwise use "Read", "Read a book", "Mow the lawn", etc
* 3b. Add habit (showcase details of inputs to create a habit), make sure to also choose current in the habit.
* 3c. Show character limitations for any appropriate input
* 3d. Add another habit, but exclude today's day.
* // 3e. Show the habits are created in firestore.

## Logging Habit Event 
* 4a. Switch to today's habits view, show that the habit with today's date is there but not the other habit. 
* 4b. Show that the checkbox, and progress circle interchange depending on the view (Todays' vs All)
* 4c. Log a habit event of the habit (showcase details of inputs to create a habit event)
* 4d. Attach image, add location 
* 4e. View habit events, show each card showing each habit event 
* // 4f. Show the habit event created in firestore

## Social
* 5a. Go to Feed, follow a user 
* 5b. Logout out of current user, restart the app (new instance) 
* 5c. Log in to the user, approve follow request
* 5d. If new regsitered user, create public and private habits, otherwise check public/private habits exist
* 5e. Log out and restart app instance
* 5e. Log in to original user check followed user and showcase its public habits



 

