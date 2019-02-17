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
