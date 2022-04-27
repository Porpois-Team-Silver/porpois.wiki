**Authors:** Chris Palmer, Devin Suttler, Eve Wichmann, Devin Barry

## Account Creation

Account creation begins when a user first launches the application. The user will be asked to provide the following information:

* Nickname (this may be whichever name the user chooses)
* Zip code (necessary to provide location specific information)

After this initial set up is complete no further account creation steps are required.<br><br>

<a href="https://ibb.co/9nVtYvw"><img src="https://i.ibb.co/8Mdc8Bz/Account-creation.png" alt="Account-creation" border="0"></a>

## Account Deletion

There are two ways to delete a user's account. The first method is by pressing the 'clear' button from the profile page. The second method is by uninstalling the application itself. <br><br>

<a href="https://ibb.co/tZzWxY8"><img src="https://i.ibb.co/dbtzLkG/Profile-page.png" alt="Profile-page" border="0"></a>

## Feed Navigation

The activity feed will display tasks to complete. When the application is first opened, the activity feed will display a list of tasks from every category. This is a randomized feed. Each color group represents a category. For example all the reddish tasks are from the connect category.
<br><br><a href="https://ibb.co/fXN2RPx"><img src="https://i.ibb.co/ZfgVskM/Screen-Shot-2022-04-18-at-14-14-37.png" alt="Screen Shot 2022-04-18 at 14.14.37" border="0"></a>

### Liked Task
By clicking either the red or green fish button, a user can like or dislike a task.<br>
Currently if a user likes a task (by clicking the green fish), they will be greeted with a message that lets the user know that the task will be displayed more often.
<br><br><a href="https://ibb.co/TtchV5d"><img src="https://i.ibb.co/yq0swJ7/Positive-vote.png" alt="Positive-vote" border="0"></a>

### Disliked Task
If a user dislikes a task (by clicking the red fish), a message will appear that alerts the user the task will no longer be displayed.
<br><br><a href="https://ibb.co/r0SBWt0"><img src="https://i.ibb.co/ZXPQZJX/Negative-vote.png" alt="Negative-vote" border="0"></a>

### Changing Categories
By clicking the 3 vertically aligned dots in the upper right-hand corner of the application, a drop down menu will appear. This dropdown menu will display a list of categories.<br><br>
<a href="https://ibb.co/C9YKJNf"><img src="https://i.ibb.co/t2vpZk9/Category-selection.png" alt="Category-selection" border="0"></a>

By selecting one of these categories, the feed will change to display only tasks from the selected category.<br><br>
<a href="https://ibb.co/02FB1PF"><img src="https://i.ibb.co/T2bKJzb/Screen-Shot-2022-04-22-at-14-43-56.png" alt="Screen Shot 2022-04-22 at 14.43.56" border="0"></a>


## Content Tailoring

The activity feed page offers positive and negative buttons to help tailor the user experience. 

In order to see more activities like the one presented to the user on their feed, they simply click the positive "Up" button to add weight to that activity type in the suggestion algorithm.

Conversely, if a user would like to see less of an activity type they may press the negative "Down" button to decrease the weight that activity type has in the suggestion algorithm. 

The 'likes' of each category are saved. The distribution of 'likes' can be seen on the user's profile page.   


## Activity Database 

Porpois has a rich and expanding library of suggested tasks for its users and already includes 140 handwritten app-tailored suggestions developed from leading experts in mental health including the American Psychological Association, Harvard Health, American Journal of Psychiatry, The British Psychological Society, and Psychology Today.

Expanding the suggested tasks to create a better and more fulfilled experience for our users has always been core to our process. For this the Porpois Activity Creator Tool was made. It allows admins to easily add a fully-implemented version of any task right to the application from our Firebase Database. It was created in Python for Windows 10 desktops.

<a href="https://ibb.co/qpJf7zP"><img src="https://i.ibb.co/hVYjLkt/porpois-activity-creator.png" alt="porpois-activity-creator" border="0"></a>