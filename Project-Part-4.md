# [Project Part 4 Requirements](https://eclass.srv.ualberta.ca/mod/assign/view.php?id=5530503)

## Notes:
In order for Habbit to work to its fullest potential, please enable location sharing and file permissions in Android settings :)

## Addressing Feedback
We received the following feedback from our TA:

OOD: 
Some of the connections are incorrect and/or missing, e.g., MainActivity is not dependent on HabitInteractionHandler, it looks like the opposite is the case in the code, and not only that, HabitInteractionHandler is also related somehow to HabitDetailsFragment, HabitEntryFragment, and HabitEventInteractionHandler, which is not reflected in the UML. Not sure why Habit, User, Profile, and HabitEvent are not related to the rest of the application. Some UML classes are not reflective of the code either, e.g., ProfileEntryFragment has more things in the code than the UML. Please make sure the UML matches the code, and that it makes sense.

- We addressed this in our new UML diagram

Test Cases:
Good test cases. UI test cases should also cover activities like LOGIN/SIGNUP etc.

- We struggled a bit this round putting together test cases as a lot of the functionalities were pretty advanced and robotium didn't cover what we needed to do for the intent testing (i.e. long presses to reorder habits)

## OO Design
![](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/_Final%20Habbit%20UML%20Class%20Diagram.png)
[UML Diagram Link](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/_Final%20Habbit%20UML%20Class%20Diagram.pdf "UML Diagram")

## UI Mockups and Story Sequences
[Interactive Figma Board](https://www.figma.com/file/JCK0rA07EZlNiiKuX16RW0/Habbit?node-id=169%3A1488)

### UI Mockups

**Habits**

![Habits.png ](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%204%20UI%20%2B%20StoryBoard/UI_Habits.PNG)

**Habit Events, Geolocation, Image**

![Habit Events, Geolocation, Image.png](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%204%20UI%20%2B%20StoryBoard/UI_Habit%20Events%2C%20Geolocation%2C%20Image.PNG)

**Login/Register**

![LoginRegister.png](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%204%20UI%20%2B%20StoryBoard/UI_LoginRegister.PNG)

**Social**

![Social.png](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%204%20UI%20%2B%20StoryBoard/UI_Social.PNG)

### Storyboard Sequence

![SB_Habbit.png](https://github.com/CMPUT301F21T41/Habbit/blob/master/doc/Project%204%20UI%20%2B%20StoryBoard/SB_Habbit.PNG)