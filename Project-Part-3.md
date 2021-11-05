# [Project Part 3 Requirments](https://eclass.srv.ualberta.ca/mod/assign/view.php?id=5530501)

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
![](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Habbit%20UML%20Class%20Diagram.png)
[UML Diagram Link](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Habbit%20UML%20Class%20Diagram.pdf "UML Diagram")

## Product Backlog
New and updated requirements are reflected in our project board. The user stories that are completed by the Project Part 3 checkpoint are marked under the [Project Part 3 milestone](https://github.com/CMPUT301F21T41/Habbit/projects/1?card_filter_query=milestone%3A%22project+part+3+--+half-way+checkpoint%22)

## UI Mockups and Story Sequences

## Sprint Planning and Reviews
We kept a record of our meeting notes, found in the sidebar of this wiki. We also kept a record of what user stories were completed each sprint, under the labels: [Sprint 1](https://github.com/CMPUT301F21T41/Habbit/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Sprint+1%22), [Sprint 2](https://github.com/CMPUT301F21T41/Habbit/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Sprint+2%22), [Sprint 3](https://github.com/CMPUT301F21T41/Habbit/labels/Sprint%203)