##### Use Case 0: Template
|  Category | Description |
|---|---|
| **Participating Actors** |  |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |  |
| **Exceptions** |  |
| **Related Artifacts** |US-5.1|


##### Use Case 1:  Make a post
|  Category | Description |
|---|---|
| **Participating Actors** | Author |
| **Goal** | Add a post to database  |
| **Trigger** | Author selects "Make a Post" button to upload new post |
| **PreCondition** | Author has signed in; Post content could not be empty|
| **PostCondition**| 1. Post is added to database <br>2.Web page switch to result page |
| **Flow** |1.	Author selects "Make a Post" button to add a post<br>2.Server sends a page to let user enter information about post <br>3.Author enters the desired post txt content <br>4.Author chooses permission to the post <br>5.Author can optionally add list of photos under 65536 bytes(unsure)<br>6.Author selects submit button<br>7.App checks information<br>8.Server sends submission result page to user.<br>9.Server database updates with new post|
| **Exceptions** | Exception 3: User enters empty post content<br>3.1 Web page shows message warning the user of the error<br>3.2 Web page stays at step 2 of basic flow<br>3.3 The post content length limit is UNKNOWN | |
| **Related Artifacts** |US-2.1, US-2.2, US-2.4-2.10|

##### Use Case 2:  Github Activities to Stream
|  Category | Description |
|---|---|
| **Participating Actors** | Author |
| **Goal** | Pull in my github activity to my “stream” |
| **Trigger** | Author selects "Pull in github" button to grab activities |
| **PreCondition** | Author has signed in; Author has github account |
| **PostCondition**| 1. Activities are added to stream in database <br>2.Web page switch to stream page |
| **Flow** |1.	Author selects "Pull in github" button to pull<br>2.Server sends a page to let user enter github username <br>3.Author enters username<br>4.Author selects "Pull" button<br>5.Server checks information<br>6. Server connects to github via OAuth<br>7.Server sends github login page to author.<br>8.Author login to github and sends info to server.<br>9.Server confirms account and update stream|
| **Exceptions** | Exception 3: User enters nonexisting username<br>3.1 Web page shows message warning user not found<br>3.2 Web page stays at step 2 of basic flow<br> Exception: 8 user login fails <br>8.1 Web page shows message warning authentication failed <br>8.2 Web page goes back to step 2 | |
| **Related Artifacts** |US-3.1|

##### Use Case 3:  Register an author
|  Category | Description |
|---|---|
| **Participating Actors** | Author |
| **Goal** | Sign up new author account on server |
| **Trigger** | Click "sign up" button |
| **PreCondition** | what? |
| **PostCondition**| New author signed up in DB |
| **Flow** | 1, User click button <br> 2, Server sends sign up page to user <br> 3, User fills account info <br> 4, User sends account info <br> 5, Server check account info <br> 6, Server register new account <br> 7, server sends success page to user |
| **Exceptions** | Exception 5: Invalid account info <br> 5.1, Server sends invalidity to user <br> 5.2, user goes back to step 3 |
| **Related Artifacts** |US-5.1, US-5.5|

##### Use Case 4: View an author
|  Category | Description |
|---|---|
| **Participating Actors** | Author |
| **Goal** | View the profile of an author |
| **Trigger** | Click on "author name" button |
| **PreCondition** | what? |
| **PostCondition**| Go to an author's profile |
| **Flow** | 1, User clicks author name <br> 2, Server sends another profile to user |
| **Exceptions** | Nothing |
| **Related Artifacts** |US-5.1|

##### Use Case 5: Manage author
|  Category | Description |
|---|---|
| **Participating Actors** | It should be handled by built in admin!! |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |  |
| **Exceptions** |  |
| **Related Artifacts** |US-5.4|

Author social part 9
	3.1. As an author, I want to pull in my github activity to my “stream”
	3.2. As an author, I want to post posts to my “stream”
	3.3. As an author, I want to delete my own posts.
	3.4. As an author, I want to befriend local authors
	3.5. As an author, I want to befriend remote authors
	3.6. As an author, I want to feel safe about sharing images and posts with my friends – images should not publicly accessible without authentication.
	3.7. As an author, I want un-befriend local and remote authors
	3.8. As an author, I want to be able to use my web-browser to manage my profile
	3.9. As an author, I want to be able to use my web-browser to manage/author my posts

##### Use Case 6: View my own posts
|  Category | Description |
|---|---|
| **Participating Actors** | Author |
| **Goal** | View all posts of an author itself |
| **Trigger** | Click "my posts" button |
| **PreCondition** | 1, author logined |
| **PostCondition**| 2, all posts of the author are shown with edit buttons |
| **Flow** | 1, Author clicks "my posts" button <br> 2, Server check authentication <br> 3, Server sends my post page to author |
| **Exceptions** | Exception 2: Authenticate failed <br> 2.1 Server sends error page to user |
| **Related Artifacts** | US-3.3 and more|

##### Use Case 7: Delete my own posts
|  Category | Description |
|---|---|
| **Participating Actors** | author |
| **Goal** | One of my post is deleted from DB |
| **Trigger** | Click "delete" button |
| **PreCondition** | 1, author finishes Use case 6 successfully |
| **PostCondition**| 1, show delete result page |
| **Flow** | 1, Author click "Delete" button followed a post <br> 2, Server delete the requested post <br> 3, server sends result page to author |
| **Exceptions** | Nothing |
| **Related Artifacts** |US-3.3|

##### Use Case 8: Photo Authentication
|  Category | Description |
|---|---|
| **Participating Actors** | Author |
| **Goal** | Check identity before loading photo |
| **Trigger** | Click on an author's images |
| **PreCondition** | 1, opened the page |
| **PostCondition**| 1, Authenticate success and send photos |
| **Flow** | 1, An author clicks on an image <br> 2, Server authenticate user <br> 3, Server sends photo to author |
| **Exceptions** | Exception 2: Authentication fails <br> 2.1 Server sends no permission page to user |
| **Related Artifacts** |US-3.6|

##### Use Case 9: Manage My Profile
|  Category | Description |
|---|---|
| **Participating Actors** | Author |
| **Goal** |  |
| **Trigger** |  |
| **PreCondition** |  |
| **PostCondition**|  |
| **Flow** |  |
| **Exceptions** |  |
| **Related Artifacts** |US-5.1|
