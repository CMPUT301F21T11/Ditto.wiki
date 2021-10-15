|**Habit**                                       |                  |                
|----------------------------------------------- | ---------------- |    
|  **Responsibilities**                          |**Collaborators** |
| Have a plan for weekly self occurrence         | User, HabitEvent |
| Have title up to 20 characters                 | User             |
| Have a reason up to 30 characters              | User             |

***


|**HabitEvent**                                  |                  |
| ---------------------------------------------- | ---------------- |
| **Responsibilities**                           | **Collaborators**|
| Have an optional comment up to 20 characters   | User             |
| Have an optional photograph                    | User             |
| Have an optional location                      | User             |
| Enable user to share habit event when done as planned| User, Habit|

***

|**User**                                        |                  |
| ---------------------------------------------- | ---------------- |
| **Responsibilities**                           | **Collaborators**|
| Add a habit with title, reason, start date     | Habit            |
| View, edit, delete Habit                       |  Habit           |
| View daily habit routine                       | Habit            |
| View, edit, delete habit events                | Habit, HabitEvent|
| Follow other users' habit                      | Habit, HabitFollow|
| Grant/deny follow permissions to other users   |Habit, HabitFollow|
| View visual indicator of users being followed  | HabitShare       |
| Share a habit event when done as planned        | Habit, HabitEvent, HabitShare|

***

 
|**HabitFollow**                                 |                  |
| ---------------------------------------------- | ---------------- |
| **Responsibilities**                           | **Collaborators**|
| Enable user to follow other users' habit       | User, Habit      |
| Grant or deny follow permission to other users | User, Habit      |
| Show habits and visual indicator of other users granted to follow                       | User, Habit             |

***


|**HabitShare**                                  |                  |
| ---------------------------------------------- | ---------------- |
| **Responsibilities**                           | **Collaborators**|
| Track missed habit events of a user            | User, Habit      |
| Track completed habit events of a user         | User, Habit      |
| Share a completed habit event when a user wants | User, Habit, HabitEvent  |
| Share missed habit events of a user            | User, Habit      |

***
### Activities ###
***

|**Login**                                       |                  |
| ---------------------------------------------- | ---------------- |
| **Responsibilities**                           | **Collaborators**|
| Show login screen                              |                  |
| Allow a user to login to the system            | User             |

***

|**Register**                                    |                  |
| ---------------------------------------------- | ---------------- |
| **Responsibilities**                           | **Collaborators**|
| Register a new user in the system              |     User         |

***

|**DueToday**                                    |                  |
| ---------------------------------------------- | ---------------- |
| **Responsibilities**                           | **Collaborators**|
| Show the list of habits due today              |     User,  Habit          |

***

|**HabitList**                                   |                  |
| ---------------------------------------------- | ---------------- |
| **Responsibilities**                           | **Collaborators**|
| Show list of habits  to user                   | User, Habit      |
| Show visual indicator of how closely a user is following a habit plan   | User, Habit, HabitEvent, HabitShare             |

***

|**Feed**                                        |                  |
| ---------------------------------------------- | ---------------- |
| **Responsibilities**                           | **Collaborators**|
| Show a scrollable list of the HabitEvents of the User and the Users they follow | HabitEvent, HabitShare |
| Create a new HabitEvent post to share | HabitEvent, HabitShare |

***


|**UserProfile**                                 |                  |
| ---------------------------------------------- | ---------------- |
| **Responsibilities**                           | **Collaborators**|
| Show a User's details                          |  User, HabitFollow |
| Search for other User to follow                |  User, HabitFollow |
| Allow a User to logout                         |  User              |
| View pending follow requests                   |  User, HabitFollow |
| View Users Following and Users the User Follows  |  User, HabitFollow |
