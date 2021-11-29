# [Project Part 4 Requirments]()

## Notes:
In order for Habbit to work to its fullest potential, please enable location sharing and file permissions in Android settings :)

## Addressing Feedback
We received the following feedback from our TA:
### User Interface
1. Once a picture or location is selected for a habit event, is there a way for the user to see details or any visual confirmation before saving that a photo or location has been selected?
2. Will there be a warning/confirmation if a user is about to delete a habit or event?
3. VERY minor, but optionally consider if Tuesday and Thursday should be differentiated in the habit add/edit fragment (they are both T right now)

- We have chosen to address these UI concerns in our mockup for the moment, but these changes are not yet reflected in our codebase (though this is planned for the next sprint).

### OO Analysis
Missing some classes, e.g., what is in charge of editing a Habit? Or adding a HabitEvent?

- This concern is addressed in our new OO diagrams

### Additional comments
Consider including some explanation with your backlog and specifically what thought processes went into it. How were story points and risk levels defined and chosen for your project?

- We have added a description to our project board that describes how risk levels and story points were chosen for our project

## Code Base of Prototype
Included in the Github repo.

Some known bugs/assumptions:
1. When we planned the user stories we wanted to complete before the Project Part 3 deadline, we chose to exclude [US 01.02.01](https://github.com/CMPUT301F21T41/Habbit/issues/4) and as a result any habit event that is logged will be "not completed on time". We plan to implement this functionality in the next project part, as soon as US 01.02.01 is finished.

## Test Cases
Intent test cases for Habbit are found in androidTest, unit test cases for each model are found in test.

## OO Design
![](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/_Final%20Habbit%20UML%20Class%20Diagram.png)
[UML Diagram Link](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/_Final%20Habbit%20UML%20Class%20Diagram.pdf "UML Diagram")

## Product Backlog
New and updated requirements are reflected in our project board. The user stories that are completed by the Project Part 3 checkpoint are marked under the [Project Part 3 milestone](https://github.com/CMPUT301F21T41/Habbit/projects/1?card_filter_query=milestone%3A%22project+part+3+--+half-way+checkpoint%22)

## UI Mockups and Story Sequences

[Interactive Figma Board](https://www.figma.com/file/JCK0rA07EZlNiiKuX16RW0/Habbit?node-id=169%3A1488)

###  UI Mockups

Habits

![Habits.jpg](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%203%20UI%20%2B%20StoryBoard/UI%20Mockups/Habits.JPG)

Habit Events, Geolocation and Maps 

![Habit Events, Geolocation, Maps.PNG](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%203%20UI%20%2B%20StoryBoard/UI%20Mockups/Habit%20Events%2C%20Geolocation%2C%20Maps.PNG)

Profile, Habit Following and Sharing

![Profile, Habit Following, Sharing.PNG](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%203%20UI%20%2B%20StoryBoard/UI%20Mockups/Profile%2C%20Habit%20Following%2C%20Sharing.PNG)

Log Habit Event, CameraPhoto

![Log Habit Event, CameraPhoto.PNG](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%203%20UI%20%2B%20StoryBoard/UI%20Mockups/Log%20Habit%20Event%2C%20CameraPhoto.PNG)

Miscellaneous 

![Misc.PNG](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%203%20UI%20%2B%20StoryBoard/UI%20Mockups/Misc.PNG)

### Story Sequence

![Storyboard sequence 01 ](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%203%20UI%20%2B%20StoryBoard/SB_vert01.PNG)
![Storyboard sequence 02](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%203%20UI%20%2B%20StoryBoard/SB_vert02.PNG)
![Storyboard sequence 03 ](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%203%20UI%20%2B%20StoryBoard/SB_vert03.PNG)

## Sprint Planning and Reviews
We kept a record of our meeting notes, found in the sidebar of this wiki. We also kept a record of what user stories were completed each sprint, under the labels: [Sprint 1](https://github.com/CMPUT301F21T41/Habbit/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Sprint+1%22), [Sprint 2](https://github.com/CMPUT301F21T41/Habbit/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Sprint+2%22), [Sprint 3](https://github.com/CMPUT301F21T41/Habbit/labels/Sprint%203)