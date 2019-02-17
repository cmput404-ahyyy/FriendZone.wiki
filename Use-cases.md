##### Use Case 1:  Post a new task
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester|
| **Goal** | Add task to requester task list  |
| **Trigger** | Requester selects "Post New Task" button to add new task|
| **PreCondition** | Task requester has app; Task requester has signed in;Needs to specify title and brief description of task; base price|
| **PostCondition**| 1. Task is added to existing task list <br>2.Task status is changed to requested |
| **Flow** |1.	Requester selects "Post New Task" button to add new task<br>2.App prompts user for information about task (title, description)<br>3.Requester enters the desired task title and descriptions<br>4.Requester can optionally add list of photos under 65536 bytes<br>5.Requester can optionally add geolocation of location of task<br>6.Requester selects submit button<br>7.App checks information<br>8.Local task list for requester is updated<br>9.Elasticsearch database is updated to include new task|
| **Exceptions** | Exception 3: User enters incorrect input<br>3.1 App shows message warning the user of the error<br>3.2 App goes back to step 2 of basic flow<br>3.2 The task title exceeds 30 chars<br>3.3 descriptions exceeds 300 chars| |
| **Related Artifacts** |US01.01.01, US01.01.02, US01.01.03|
##### Use Case 2:  View the list of requesters’ tasks
|  Category | Description |   
|---|---|  
| **Participating Actors** | Task requester|
| **Goal** | Show list of tasks that requester has requested|
| **Trigger** |Select on "View/Edit" button to view list of my tasks|
| **PreCondition** | 1.The requester is registered in the app and logged in.<br>2. Tasks must belong to requester<br>3. Requester must have requested at least 1 task|
| **PostCondition**| 1.The requester views all his requested tasks<br>2.Tasks are viewable |
| **Flow** |1. Requester selects on ‘View/Edit’<br>2. App displays list of tasks that belong to the requester|
| **Exceptions** |1. Requester has no internet connection<br>1.1 Displays list of local tasks<br>1.2 Displays warning message, saying that no connection is present| |
| **Related Artifacts** |US01.02.01|